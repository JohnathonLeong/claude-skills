# Sensor formatting and GNSS checks

## Formatting at the start of run()
- `formatIMU()`, `formatGNSS()`, `formatOdo()` turn raw client data into formatted structs;
  everything downstream (Initialization, INSGPS) uses formatted data only.
- Each formatted struct: `mTime`, `mTimeInterval` (updated on every new sample regardless
  of checks), `mValid` (new data that passed the checks), then the content.
- The formatting functions decide whether there is new data; the engine does not need to know.
- Odometer: cumulative signed i64 counts; increment = current - previous (negative =
  reversing, valid); displacement = k * (1 + dk) * dCounts; first reading only sets the
  baseline; implausibly large increments rejected. Any hardware counter wrap is unwrapped
  by the client before the i64 reaches the engine.
- Timing comes from each sample's time stamps, not from nominal rates; missing epochs
  lengthen the interval. 5 Hz measurements are applied at the first IMU sample with
  time >= epoch time.
- GNSS height must reach the engine as ellipsoidal (WGS-84); geoid conversion is the
  client's job.

## GNSS quality: isGoodGNSS()
`formatGNSS()` calls `SensorChecker::isGoodGNSS()`, which calls two private checks; an
epoch passes only if both pass, and GNSS is used after **5 consecutive passing epochs**
(any failure resets the count; the first epoch counts as failed).

### isGoodGNSS_Accuracy() (placeholder limits)
| Criterion | Limit | Basis |
|---|---|---|
| Horizontal position accuracy (posAcc) | <= 5 m | PX4 uses 3 m (was 5 m) |
| Horizontal velocity accuracy (velAcc) | <= 1.0 m/s | PX4 0.5 m/s (was 1.0); Geotab 1 m/s |
| HDOP | <= 3.0 | DOP 1-2 excellent, 2-5 good |
| VDOP | <= 3.375 | |
| PDOP | <= 4.5 | PX4 2.5 |
(DOP limits were set 25% below first proposals at the INSGPS user's request.)

### isGoodGNSS_Multipath(): position-jump check
Motivation: under foliage the accuracy figures can all pass while the position jumps by
metres. Doppler velocity is less affected by multipath than code position, so use
velocity to check position. Low computation:
```
ref      += 0.5 * (preVel + curVel) * mTimeInterval;     // last good position carried forward
threshold = 1.0 m + 3 * velAcc * tSinceGood;             // grows while no good epoch
fail if |cur - ref| > threshold on N or E
on pass: ref = cur (re-anchor), tSinceGood = 0
timeout: re-anchor after 10 s without a pass
```
- Reference = last *good* position, not the previous received one: with the previous one,
  a lasting multipath offset is accepted after one epoch and the jump back is flagged.
  With the last good one, the offset fails for as long as it lasts and the jump back passes.
- N and E checked separately; no matrices, no sqrt; position in metres from LLH by a
  flat-earth conversion.
- First epoch sets the reference and counts as failed; persistence (5 epochs) applies.
- Checked on every new epoch. No published ready-made threshold; tune with logs.
