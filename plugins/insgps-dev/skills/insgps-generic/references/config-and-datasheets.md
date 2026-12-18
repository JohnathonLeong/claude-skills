# Configuration files and IMU datasheet parameters

## Scheme (client side; the engine never reads files)
- `configHardware.ini` selects a model per hardware item:
  `[IMU] model=generic` -> `configHardwareIMUGeneric.ini` in the same folder.
- One sub-file per item: `configHardware<Section><Name>.ini` (IMU, GNSS, Odometer, Vehicle).
- File names camelCase; acronyms (IMU, GNSS) stay in capitals.
- Keys as the user names them (INSGPS user: capitalized, no units in the name, e.g.
  `LeverArmGNSSX`, `PosStdDev`); units in comment lines above each key. Put comments on
  their own lines: many INI parsers do not accept a comment after a value.
- The client converts to SI and passes values through reset(). Frames are fixed by the
  architecture, not configured.
- Keep only what the algorithm uses. Not needed: nominal rates (timing comes from time
  stamps), counter width (client unwraps into i64), height reference (client delivers
  ellipsoidal height).

## Example files (placeholders)
```ini
; configHardwareIMUGeneric.ini  - gyro errors called "drift", accel errors "bias"
[IMU]
; deg/s
GyroRange = 2000
; deg/h, in-run drift stability (datasheet: in-run bias stability / bias instability)
GyroInRunDriftStability = 10
; s, correlation time of the in-run drift (first-order Gauss-Markov)
GyroDriftCorrelationTime = 300
; deg/sqrt(h)
GyroAngularRandomWalk = 0.21
; deg/h, turn-on drift repeatability, 1 sigma
GyroDriftRepeatability = 360
; g
AccelRange = 16
; mg
AccelInRunBiasStability = 0.04
; s
AccelBiasCorrelationTime = 300
; m/s/sqrt(h)
AccelVelocityRandomWalk = 0.082
; mg, turn-on bias repeatability, 1 sigma
AccelBiasRepeatability = 5.0

; configHardwareGNSSGeneric.ini
[GNSS]
; m and m/s, one value for all axes
PosStdDev = 2.5
VelStdDev = 0.1

; configHardwareOdometerGeneric.ini
[Odometer]
; fraction, initial std of the scale factor error
ScaleFactorErrorStdDev = 0.01

; configHardwareVehicleGeneric.ini
[LeverArm]
; metres, IMU to sensor, vehicle frame
LeverArmGNSSX = 0.0
LeverArmGNSSY = 0.0
LeverArmGNSSZ = 0.0
LeverArmOdoX = 0.0
LeverArmOdoY = 0.0
LeverArmOdoZ = 0.0
[ScaleFactor]
; metres per count (wheel circumference / counts per revolution)
ScaleFactorOdo = 0.02
```

## IMU datasheet parameters (compared: VectorNav VN-100, Analog Devices ADIS16545/7, SBG Pulse-80)
| Parameter | Datasheet names | Use |
|---|---|---|
| Range | Range / Dynamic range / Measurement range | Saturation check only |
| In-run bias stability (short-term bias/drift) | In-run bias stability / In-run stability / Bias instability | Q of bias/drift states (with correlation time) |
| Random walk | Noise density (VN-100) / Angular & velocity random walk (ADIS, SBG) | Q of attitude/velocity |
| Bias repeatability (long-term bias/drift) | Bias repeatability / One-year bias repeatability | Initial P of bias/drift states |
| Correlation time | rarely given; from the Allan curve minimum or tuning (100-1000 s typical) | Q of bias/drift states |
| Scale factor error | Scale factor error / Sensitivity repeatability / Linearity | Only with scale-factor states, or as Q inflation |
| Misalignment | Misalignment / Alignment error | Not modelled in an 18-state filter |
| Bandwidth | Bandwidth / -3 dB bandwidth | Not used |

Conversions: ARW [deg/sqrt(h)] = noise density [deg/s/sqrt(Hz)] x 60;
VRW [m/s/sqrt(h)] = noise density [mg/sqrt(Hz)] x 9.81e-3 x 60.

Reference values:
| | VN-100 | ADIS16545 (+-450 deg/s, 8 g) | SBG Pulse-80 |
|---|---|---|---|
| Gyro in-run stability | < 10 deg/h (5 typ.) | 0.8 deg/h | 0.05 deg/h |
| Gyro ARW | 0.21 deg/sqrt(h) (from 0.0035 deg/s/sqrt(Hz)) | 0.07 deg/sqrt(h) | 0.012 deg/sqrt(h) |
| Gyro bias repeatability | - | 63 deg/h | 7 deg/h (1 year) |
| Accel in-run stability | < 0.04 mg | 2.8 ug | 6 ug |
| Accel VRW | 0.082 m/s/sqrt(h) (from 0.14 mg/sqrt(Hz)) | 0.008 m/s/sqrt(h) | 0.02 m/s/sqrt(h) |
| Accel bias repeatability | - | 1.0 mg | 1000 ug (1 year) |

Sources: [VN-100 product page](https://www.vectornav.com/products/VN-100),
[VN-100 SMD datasheet v7.0](https://metromatics.com.au/wp-content/uploads/2025/12/VN100SMD-Datasheet-v7.0-DS100-SMD-70-R1.pdf),
ADIS16545/16547 datasheet Rev. A (Analog Devices), SBG Pulse-80 datasheet MK062EN v1.2.
