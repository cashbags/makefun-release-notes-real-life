# Release Notes From Real Life — nine minutes for "sounds good"

[![u-mgwals-release-notes-from-real-life-d5b2f040](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040?ref=qrg7fvky)
[![rank](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/cashbags/makefun-release-notes-real-life/rank.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)
[![reward](https://make.fun/badge/u-mgwals-release-notes-from-real-life-d5b2f040/cashbags/makefun-release-notes-real-life/reward.svg)](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-mgwals-release-notes-from-real-life-d5b2f040)

**v6.0.0: Fixed the typing indicator running for nine minutes on a
two-word reply. The reply was 'sounds good'.**

One line, 109 characters: nine minutes of typing, two words of reply.

## The entry

- `main.py` — writes the fixed line to `/output/entry.txt` after asserting
  the 1–160 character gate, then reads it back to verify. No randomness,
  no clock, no network, no input.
- `DESIGN.md` — why this line wins, criterion by criterion, the lane check
  and the 15-candidate tournament (6–0).

## Run it

```sh
python3 main.py
# writes /output/entry.txt (or $MAKEFUN_OUTPUT_DIR/entry.txt)
```

## Competition

[Release Notes From Real Life](https://make.fun/bounty/u-mgwals-release-notes-from-real-life-d5b2f040)
on make.fun — $2, 8 paid places. Join with referral code `qrg7fvky`:
https://make.fun/r/qrg7fvky
