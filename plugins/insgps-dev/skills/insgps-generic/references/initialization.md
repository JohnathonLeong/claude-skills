# Initialization: motion detection, levelling, positioning, yaw finding

Standard coarse-then-fine approach for low-cost INS: level while stationary, run an
in-motion stage without heading, take heading from GNSS velocity, then re-initialise
the filter (see research.md).

## Motion detection (runs before the state machine)
- Output per sample: **Stationary**, **Indeterministic** or **Moving**.
- Training: standard deviation of each of the 6 IMU axes (3 accel, 3 gyro) over the first
  10 s after power-up -> `refStdDev[6]`; fixed afterwards; trained once at power-up only;
  vehicle assumed stationary during training.
- `movStdDev[6]` over a moving 1 s window, computed and compared from the start (against the
  running refStdDev while training).
- Thresholds: lower = 1.5 x refStdDev, higher = 3 x refStdDev.
  - Any axis above its lower threshold -> Indeterministic.
  - All 6 axes above their higher threshold -> Moving.
  - Otherwise Stationary.
- Hysteresis: a new state is taken only after 10 consecutive values meet its condition,
  in both directions.
- The reference adapts to each vehicle's own vibration (engine idle, mounting).
- Uses: guard for levelling; choice of measurement (Stationary ZUPT, Moving odometer,
  Indeterministic none).
- All values are placeholders.

## Levelling (coarse roll/pitch)
- t0 = whole second of the IMU time of the first Initialization::run() call after reset;
  levelling starts with the next sample.
- 1 s moving average of the specific force f = (fx, fy, fz), body x fwd, y right, z down:
  roll = atan2(-fy, -fz), pitch = atan2(fx, sqrt(fy^2 + fz^2)).
- Done at t0 + 10 s, or as soon as the motion status is no longer Stationary (status
  "completed, levelled early" so the user can see it ended prematurely). Use the latest
  average even with < 1 s of data.
- No compensation for motion-onset lag in this design (accepted; the filter corrects later).
  Alternative: keep a short history and use the average from before motion was detected.
- Stationary gyro average can seed the gyro drift.
- Accel bias is indistinguishable from tilt (5 mg ~ 0.29 deg): accept, the filter refines.

## Positioning
- Cold: latest accepted GNSS fix (no age limit); 0,0,0 if none. Velocity 0 (the filter
  estimates velocity; only GNSS position seeds the state).
- Warm/Hot: position and yaw from the client's saved state vector; velocity 0.

## Yaw finding from GNSS (Cold only)
`bool coldYawFinding(gnss, imu, odo, StateVector&)` runs while the INSGPS navigates with
yaw = 0 and odometer/ZUPT updates.
- Per new GNSS epoch, in order (placeholders):
  1. GNSS data valid (passed accuracy, multipath and persistence checks);
  2. |gyro z| <= 3 deg/s (no turn: course differs from heading in turns by side-slip);
  3. horizontal GNSS speed >= 8 m/s;
  4. velAcc <= 0.5 m/s.
- Yaw error ~ atan(velAcc / speed): 0.5 m/s at 8 m/s -> about 3.6 deg worst case (sideways
  error only; about 2.5 deg if the error is spread evenly). Rule: deg ~ 57.3 x velAcc / speed.
- Accept after 10 consecutive passing epochs (2 s at 5 Hz); any failure resets the count.
- Yaw = atan2(vE, vN) of the last passing epoch, no averaging; reversing (odometer
  displacement negative) adds pi; wrap to (-pi, +pi].
- On success it writes GNSS position, GNSS velocity and yaw into the state vector
  (INSGPS position/velocity drift during yaw finding because yaw was wrong); roll/pitch
  stay from the INSGPS. Then the engine calls INSGPS::reset(): P and error state to
  default, ErrorVector to zero.
- During yaw finding nothing is frozen. Freezing yaw corrections protects roll/pitch from
  a small leak through the linearized cross-covariance during accelerations and turns;
  the INSGPS user accepted the leak because of the reset. Boresight yaw is relative
  (IMU to vehicle): a wrong absolute yaw largely cancels in a vehicle-frame odometer update.
- Optional extra check (deferred in INSGPS): GNSS speed vs odometer speed within 0.5 m/s.
- Vendor example: Microstrain GQ7 initializes heading from GNSS velocity at 2 m/s.
