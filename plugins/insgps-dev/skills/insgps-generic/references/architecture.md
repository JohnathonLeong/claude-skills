# Architecture pattern

## Layers
- **Client** (post-processing log replay first; later real-time embedded and
  hardware-in-the-loop): reads config files, logs and saved state, converts units to SI,
  owns the solution and error vectors, calls the engine. Replay and live use the same
  engine code path; every input carries its own timestamp.
- **NavEngine** (passive core): `reset()` and `run()` only; no file I/O, no clock, no OS calls.

## Interface (example signatures, C++11 without the standard library)
```cpp
void NavEngine::reset(TypeNavReset resetType, const StateVector& stateVector /*, config */);
int  NavEngine::run(TypeNavCommand navCommand,
                    const SensorRawGNSS& gnss, const SensorRawIMU& imu, const SensorRawOdo& odo,
                    StateVector& stateVector, ErrorVector& errorVector,
                    NavOutputESKFStdDev& eskfStdDev, NavOutputAlgoStatus& algoStatus);
```
- Pass enums by value; structs by reference (`const&` for inputs).
- The reset type (Cold / Warm / Hot) comes in as an enum; configuration reaches the engine
  as reset() parameters and each class stores what it needs.
- The command enum (NONE / START_ALGO) is passed directly; no wrapper struct.
- Output structs: `NavOutputESKFStdDev { f64 mData[18]; }` = sqrt(diag(P)) in error-state
  order; `NavOutputAlgoStatus` = separate members for the state machine value, the INSGPS
  status flags and later diagnostics (init status, motion status, GNSS quality). Prefer a
  struct over packing several statuses into one int.

## State machine
```
IDLE --START--> INITIALIZATION --(Cold)--> COLD_YAW_FINDING --yaw found--> INSGPS
                               --(Warm/Hot)-------------------------------> INSGPS
any state --reset()--> IDLE
```
- Levelling time is counted from the first Initialization::run() call after reset
  (whole second of its IMU time).
- During COLD_YAW_FINDING the INSGPS runs with yaw = 0 and odometer/ZUPT only.

## Classes
| Class | Owner | Role |
|---|---|---|
| NavEngine | client | Formatting functions, motion detection, state machine; passes data only |
| Initialization | NavEngine | `reset()`, `StatusInit run(gnss, imu, odo, motion, StateVector&, ErrorVector&)`, `bool coldYawFinding(gnss, imu, odo, StateVector&)` |
| MotionDetector | NavEngine | `StatusMotion run(const SensorFormattedIMU&)`: Stationary / Indeterministic / Moving |
| SensorChecker | NavEngine (called by formatGNSS) | `isGoodGNSS()` = private `isGoodGNSS_Accuracy()` + `isGoodGNSS_Multipath()` + persistence |
| INSGPS | NavEngine | `reset()`, `int run(...)` returning ESKF status flags; manages when FreeINS and ESKF run |
| FreeINS | INSGPS | Mechanization (WGS-84, NED, DCM propagation) |
| ESKF | INSGPS | 18-state filter; clears its own error state, applies the feedback |

INSGPS status flags: 0 FreeINS only, +1 ESKF propagation, +2 ZUPT, +4 odometer, +8 GNSS.

## Initialization status enum (example of naming what is running vs completed)
```cpp
enum StatusInit {
    STATUS_INIT_COLD_LEVEL_RUNNING__POS_RUNNING,
    STATUS_INIT_COLD_LEVEL_COMPLETED__POS_RUNNING,
    STATUS_INIT_COLD_LEVEL_RUNNING__POS_COMPLETED,
    STATUS_INIT_COLD_COMPLETED,
    STATUS_INIT_COLD_COMPLETED_LEVEL_EARLY,          // vehicle moved before levelling time ended
    STATUS_INIT_WARMHOT_LEVEL_RUNNING__POS_COMPLETED,
    STATUS_INIT_WARMHOT_COMPLETED,
    STATUS_INIT_WARMHOT_COMPLETED_LEVEL_EARLY
};
```
Note: identifiers containing `__` are reserved in C++; the INSGPS user accepted that risk.

## Data structs
- Raw (from the client): `SensorRawIMU`, `SensorRawGNSS` (week, seconds, LLH, velocity,
  posAcc, velAcc, DOPs, satellites), `SensorRawOdo` (cumulative signed i64 counts).
- Formatted (made at the start of run()): `SensorFormatted*` with `mTime`, then
  `mTimeInterval` (time since the previous sample, always updated on new data) and
  `mValid` (new data that passed the checks), then the content.
- Vectors: struct wrapping a fixed array + an `Index*` enum with `*_SIZE`.
