# Delta tracking test files

**[Download everything (ZIP, 72 MB)](https://github.com/shahertayfour/delta-tracking-test-files/releases/download/v1/Delta_tracking_test_files_20261223.zip)**

```
DELTA TRACKING TEST FILES - 22 and 23 December 2026, newest tracker (N7)

The drone finds a delta wing with its thermal camera, locks on, and turns itself to keep the wing centred.
It was fixed to a rotation stand (it could turn, not fly) and the wing was moved by hand.

VIDEO
run_23dec_1505       tracking, 20 s: typical distance from centre 9 px, within 60 px 91% of the time
run_23dec_1503       tracking, 25 s: 19 px, 82%
run_22dec_1819       tracking, 87 s: 27 px, 78%, three short lock losses (0.7, 3.7 and 0.5 s)
run_23dec_1455, 1458, 1516   armed, no target, no self-steering
presentation_en/ar   full presentation, made from the 22 December run
target_only_en/ar    EDITED: background removed afterwards; the camera saw the full room

LOG
runs_23dec_1433_1534.csv   all armed runs of 23 December
run_22dec_1819.csv         the 22 December run
stand_a_*, stand_b_*       recorded clips replayed while the real motors turned the drone (6 + 7 clips)
Main columns of the run logs: t (s); armed, offboard (1 = on); goal_fresh (1 = target seen);
sv_du, sv_dv (px from centre, right and down); roll_flu, pitch_flu, yaw_deg (degrees); m1-m4 (motor outputs).
stand_*_tracker.csv has no header: time (ns), picture time (ns), target seen (1 or 0), x, y.

PLEASE NOTE
- Close-range stand tests only. Not tested: free flight, outdoors, long range.
- The wing moved differently in each run, so the runs do not prove one is better than another.
- People are blurred automatically; the blur sometimes covers other things too.
- Three 23 December videos are trimmed. The 15:17 run (no target) has no video, but is in the log.
- Flight controller logs (.ulg) are not included.
```
