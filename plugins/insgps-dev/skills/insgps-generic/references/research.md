# Research: pitfalls and published values (web searches 2026-12-15 to 2026-12-18)

Overall: level-while-stationary, in-motion stage without heading, heading from GNSS
velocity, then re-initialise = the standard coarse-then-fine approach for low-cost
INS (Ouyang & Wu https://arxiv.org/pdf/2102.12220v2.pdf ; https://arxiv.org/pdf/2210.06510).

## Initialization (levelling & positioning)
| # | Pitfall | Choice made in the INSGPS project |
|---|---|---|
| 1 | Motion detection lags motion onset; window may contain acceleration (0.1 m/s^2 ~ 0.6 deg pitch). Proposed: use a pre-motion window. (US7860651, EP1760431) | Address separately (deferred) |
| 2 | Vibration in the averaging window (arXiv 2305.02016, US9909872) | Nothing to do unless MotionDetector reports Indeterministic |
| 3 | Accel bias indistinguishable from tilt (5 mg ~ 0.29 deg) | Accepted, nothing to do |
| 4 | Partial window if ending within the first second | Use latest available moving average |
| 5 | MEMS turn-on warm-up bias drift | Nothing for now |
| 6 | First GNSS fixes after receiver cold start can be poor | GNSS quality checker with persistence |
| 7 | Single fix vs averaging | Use latest fix |
| 8 | Height reference MSL vs ellipsoid | Client delivers ellipsoidal height |
| 9 | Position is the antenna's (lever arm) | Lever arms in the vehicle config file (zero for now) |
| 10 | t0 rounding if START sample stamped before the whole second | Trust the client |

## Yaw finding and navigation
- Odometer alone is 1-D; odometer + NHC form a 3-D speedometer that makes attitude
  observable (Wu et al. https://arxiv.org/pdf/1409.1078 ; KAIST
  https://acl.kaist.ac.kr/wp-content/uploads/2021/10/2021IJAT_HYJ.pdf). -> NHC used (folded into a 3-D odometer update).
- Wrong ZUPT worse than missed ZUPT; fixed tight ZUPT noise -> overconfidence
  (https://pmc.ncbi.nlm.nih.gov/articles/PMC4170787 ;
  https://www.mdpi.com/1424-8220/26/10/3033/htm ;
  https://docs.ros.org/en/api/ov_core/html/update-zerovelocity.html).
- Large heading error breaks small-angle error models; EKF may diverge or report
  inconsistent yaw (arXiv 2102.12220, 2210.06510, 2406.02161). -> freezing yaw corrections
  during yaw finding is the cautious option; INSGPS froze nothing and resets the filter
  when yaw is found.
- GNSS course unreliable at low speed (~1 km/h floor), assumes no sideslip and
  straight steady path (US8019543; SBG Systems
  https://www.sbg-systems.com/wp-content/uploads/Robust-Single-Antenna-INS-Initialization-for-Low-Dynamic-Applications.pdf ;
  https://arxiv.org/pdf/2309.09696). No agreed speed threshold in sources (Microstrain GQ7 uses 2 m/s; INSGPS chose 8 m/s with velAcc <= 0.5 m/s).
- GNSS course = vehicle heading, ESKF yaw = IMU yaw: boresight yaw enters initial
  yaw; include its prior in yaw uncertainty and correlate the two states at reset.
- Roll/pitch ambiguous in steady straight motion (US11940277): improve mainly with
  acceleration/turns; do not require convergence before completing yaw finding.
- Roll boresight unobservable with odometer/NHC (KAIST 2021): 18 states, no roll boresight.


## GNSS quality thresholds
Criteria: position accuracy, velocity accuracy, DOP. Values found:
- PX4 EKF2 GPS checks: horizontal position error 3 m (lowered from 5 m in 2018), speed
  accuracy 0.5 m/s (from 1.0 m/s), PDOP 2.5; all must pass for about 10 s.
  https://gitlab.tudelft.nl/aruizgarcia1/Firmware/-/commit/c2fcef8fc1312144fe8ed5778b9b92e1a8bcecc1.patch ,
  https://squid.nt.tuwien.ac.at/gitlab/platzgummer/qgroundcontrol/commit/cc5954b49e87d74a898da5aba22740b54a834c19 ,
  https://discuss.px4.io/t/position-mode-failed/19559
- Geotab: speed accuracy estimate within 1 m/s. https://support.geotab.com/mygeotab/doc/gps-summary
- Maritime: alarm when HDOP exceeds 5-6; open ocean HDOP <= 2.
  https://www.maritimeglobalsecurity.org/media/2cwigtc4/2025-jamming-and-spoofing-2nd-ed-web.pdf
- DOP ratings: 1-2 excellent, 2-5 good, 5-10 moderate, 10-20 fair, > 20 poor.
  https://wikipedia.com/wiki/GDOP , https://www.singularxyz.com/blog_detail/155
- u-blox accuracy estimates (hAcc/sAcc) grow slowly after loss of lock; defaults favour
  availability. https://logiqx.github.io/gps-wizard/filtering ,
  https://www.u-blox.com/en/blogs/tech/tips-to-improve-position-accuracy-of-standard-precision-GNSS-receiver
- Patent / vendor practice: PDOP masks plus innovation (residual) gating, or scaling the
  measurement noise with the reported accuracy. https://patents.google.com/patent/US8825396B2/en ,
  https://docs.inertialsense.com/user-manual/com-protocol/DID-descriptions/

## GNSS multipath / position-jump check
- Doppler velocity is less affected by multipath than code position, so velocity can check
  position (arXiv 2510.00524, https://arxiv.org/pdf/2510.00524).
- NASA: navigation filter predicts the position change from the velocity solution and checks
  new measurements against it. https://ntrs.nasa.gov/api/citations/20190034171/downloads/20190034171.pdf
- Vegetation: consistency checks degrade with many small outliers.
  https://ieeexplore.ieee.org/document/11593804/
- Doppler residual gating with velocity-dependent threshold (patent):
  https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12345793
- No published ready-made threshold for a receiver-solution-level check; tune with logs.

## Yaw from GNSS velocity
- Microstrain GQ7 kinematic alignment: heading from GNSS velocity once speed > 2 m/s;
  assumes forward travel (reverse violates it).
  https://s3.amazonaws.com/files.microstrain.com/GQ7%20User%20Manual/user_manual_content/ekf/Filter%20Initialization.htm
- GNSS heading poor at low speed: https://arxiv.org/pdf/2309.09696 ; low-speed source
  switching: US patent 10024977.
