# INSGPS: FreeINS + 18-state ESKF

## Split
- **FreeINS**: mechanization (full WGS-84, NED, Earth rate and transport rate), nominal
  attitude as a DCM (body to NED) with DCM propagation (re-orthonormalize periodically);
  actual dt between IMU samples. IMU data corrected with ErrorVector before use.
- **ESKF**: resetting error-state filter; clears its own error state at the start of each
  ESKF cycle, propagates P, applies measurement updates, then applies the feedback.
- **INSGPS**: only decides when FreeINS and ESKF run and passes data; returns status flags
  (0 FreeINS only, +1 propagation, +2 ZUPT, +4 odometer, +8 GNSS).

## Error states (1-based)
| States | Content | Units |
|---|---|---|
| 1-3 | position error N, E, height (up) | m |
| 4-6 | velocity error N, E, D | m/s |
| 7-9 | Euler-angle error roll, pitch, yaw | rad |
| 10-12 | accelerometer bias x, y, z | m/s^2 |
| 13-15 | gyro drift x, y, z | rad/s |
| 16-17 | boresight pitch, yaw (IMU to vehicle) | rad |
| 18 | odometer scale factor error | - |
- Roll boresight not estimated (unobservable with odometer + NHC).
- Height error positive up while velocity is NED: dh_dot = -dv_D. Keep every equation
  consistent with that mix.
- Euler order aerospace ZYX; yaw from north clockwise; pitch nose up positive; roll right
  side down positive; gravity positive down. Euler error model is singular at pitch
  +-90 deg (fault status).

## Feedback (error = estimated - true)
- States 1-9 correct the solution: lat -= dN/(Rm+h); lon -= dE/((Rn+h) cos lat); h -= dh;
  velocity; attitude by DCM -> Euler, subtract, rebuild DCM; wrap yaw. Known limit: poles.
- States 10-18 are accumulated into the ErrorVector (9 entries); 1-9 are not kept.
- The ESKF applies the feedback; it receives the solution, DCM and ErrorVector by reference.
- Output standard deviations: sqrt(diag(P)) in error-state order (position in metres).

## Measurements (chosen by motion status)
| Measurement | Rate | When |
|---|---|---|
| GNSS position + velocity | 5 Hz | Navigation state only, after the GNSS checks |
| Odometer displacement + NHC (3-D) | 5 Hz | Moving |
| ZUPT | 5 Hz | Stationary |
- Indeterministic: no measurement.
- **Odometer + non-holonomic constraint**: vehicle-frame displacement [k(1+dk) dCounts, 0, 0]
  (lateral = vertical = 0 is the constraint) resolved into the body frame through the
  boresight pitch/yaw; all 3 components compared with the INS displacement over the epoch.
  Makes boresight pitch/yaw observable; lateral/vertical rows use NHC noise (0.1 m/s x dt,
  placeholder). Not valid during skids or wheel slip.
- **ZUPT** in NED at 5 Hz (100 Hz updates are 20x the cost and strongly correlated ->
  overconfident). Noise 0.01-0.05 m/s placeholder. A wrong ZUPT is worse than a missed one.
- Order at a combined epoch (proposed): GNSS, then odometer, then feedback.

## Resets
- At yaw found (Cold): P and error state to default; ErrorVector to zero; solution
  position/velocity/yaw from GNSS, roll/pitch kept.

## Process noise Q (from the IMU config file)
| States | Continuous noise q per axis |
|---|---|
| 1-3 position | 0 |
| 4-6 velocity | VRW^2 (VRW in m/s/sqrt(s) = m/s/sqrt(h) / 60) |
| 7-9 attitude | ARW^2 (ARW in rad/sqrt(s) = deg/sqrt(h) x pi/180 / 60) |
| 10-12 accel bias | 2 sigma^2 / tau (first-order Gauss-Markov: in-run stability + correlation time) |
| 13-15 gyro drift | 2 sigma^2 / tau |
| 16-18 boresight, odometer scale factor | 0 or a small random walk (project choice) |
- Discrete: roughly q x dt per IMU step.
- In-run stability is the Allan minimum, not the Gauss-Markov sigma: sigma ~ stability /
  0.664, or use it as is and tune.
- Unmodelled effects (scale factor, misalignment, temperature, vibration rectification,
  g-sensitivity) -> inflate Q when tuning (e.g. x1.5-3).
- Initial P: bias/drift repeatability (turn-on); boresight prior; odometer scale-factor
  error std; roll/pitch from levelling quality; yaw at yaw-found ~ the yaw-finding error.
