---
name: insgps-generic
description: Generic design knowledge for INS/GNSS/odometer land-vehicle navigation (INSGPS) - passive engine with reset()/run() and an IDLE -> INITIALIZATION -> COLD_YAW_FINDING -> NAVIGATION state machine, Cold/Warm/Hot resets, sensor formatting and GNSS quality/multipath checks, IMU motion detection, levelling and yaw-from-GNSS initialization, 18-state error-state Kalman filter (FreeINS + ESKF), ZUPT / odometer+NHC / GNSS updates, Q from IMU datasheets, configuration file conventions, and researched pitfalls with sources. Use when designing, reviewing or coding any INS/GNSS/odometer navigation algorithm; a project's own architecture skill overrides it.
---

# INSGPS: generic INS/GNSS/odometer navigation design

Distilled from the INSGPS project (portable C++11 core, land vehicle, MEMS IMU 100 Hz,
GNSS 5 Hz, wheel odometer 5 Hz). Everything here is a **starting point**: values are
placeholders to tune with logged data, and a project skill's decisions win.
Also use `design-discussion-workflow` (how to run the design with this user),
`cpp11-portable-no-stdlib` and `qtcreator-msvc2017-build` from this plugin.

## Reference files
| File | Contents |
|---|---|
| `references/architecture.md` | Engine interface, state machine, resets, class split, data flow, output structs |
| `references/initialization.md` | Motion detection, levelling, positioning, yaw finding from GNSS, handover |
| `references/sensor-checks.md` | Sensor formatting, GNSS accuracy/DOP thresholds, multipath (position-jump) check, persistence |
| `references/eskf.md` | 18-state ESKF: states, conventions, feedback, measurements (ZUPT, odometer+NHC, GNSS), Q and P |
| `references/config-and-datasheets.md` | Config file scheme and naming, IMU datasheet parameters and how they map to Q/P |
| `references/research.md` | Pitfalls found in literature/patents/vendor docs, with sources |

## Core pattern (short version)
- **Passive engine**: the client owns time, files and the solution; the engine has no I/O,
  no clock, no own estimate. `reset(resetType, stateVector, config)` any time;
  `run(command, gnss, imu, odo, stateVector&, errorVector&, stdDev&, algoStatus&)` once per
  IMU sample. Raw sensor structs in, formatted structs used inside.
- **State machine**: IDLE -> INITIALIZATION (levelling + positioning) -> COLD_YAW_FINDING
  (Cold reset only) -> INSGPS (navigation); any reset -> IDLE; a start command leaves IDLE.
  Power-up = Warm reset. Cold = nothing known; Warm/Hot = position/attitude and sensor
  errors seeded from the client's saved state.
- **Class split**: the engine and the INSGPS class only call functions and pass data
  ("orchestrators do not manipulate data"); work is done in Initialization, MotionDetector,
  SensorChecker, FreeINS (mechanization) and ESKF (filter, feedback).
- **Order inside run()**: format raw sensors (GNSS quality check inside formatGNSS) ->
  motion detection (before the state machine) -> state machine.
- **Two vectors owned by the client**: solution StateVector (lat, lon, h, v NED, roll,
  pitch, yaw) and ErrorVector (accel bias, gyro drift, boresight pitch/yaw, odometer scale
  factor). The ESKF owns its 18-element error state and 18x18 P, cleared/fed back each cycle.
- **Measurements by motion status**: Stationary -> ZUPT; Moving -> odometer (+NHC) and,
  in navigation only, GNSS; Indeterministic -> none.
- **Angles in radians** everywhere inside the engine; yaw wrapped to (-pi, +pi].

## Rules when using this skill
- Present values as placeholders and say where they came from (literature, vendor,
  datasheet, or this project's choice).
- When a user's design differs from this pattern, follow the user and note the difference
  once; do not argue it again.
- Keep frames explicit: NED navigation frame; body (IMU) and vehicle frames x forward,
  y right, z down; boresight = small IMU-to-vehicle angles.
