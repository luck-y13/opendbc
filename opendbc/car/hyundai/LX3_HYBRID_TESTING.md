# 2026 Palisade Hybrid (LX3 HEV): test checklist for the palisade-hybrid fork

Purpose: decide when the panda RX-check fix (commit 2ecc41cb) and the fork are solid enough to propose upstream. Keep this file updated in this branch; tick items as they are verified from logs, not from feel alone.

Software under test: luck-y13/sunnypilot `palisade-hybrid` with opendbc_repo from luck-y13/opendbc `palisade-hybrid`. Device: comma 3X on the car's N harness (swapped pins). Safety model hyundaiCanfd, panda firmware is a debug-signed build from this tree.

## Snapshot (update as we go)
- [x] Hybrid fingerprints as HYUNDAI_PALISADE_LX3 (exact FW match).
- [x] Panda RX checks valid: `safetyRxChecksInvalid` 0.0% in three routes (parked, manual drive, engaged drive).
- [x] Stock cruise stays on once engaged (5 stretches, 11 to 38 s), no 0x10B cancel frames.
- [x] Openpilot lateral (MADS) tracks: at >=25 mph hands-off, median error 0.19 deg, p99 1.7 deg.
- [x] Lane changes worked (3).
- [~] EV/engine transitions: the driver reports the engine kicked in a few times during the engaged drive (route 0000000e, 581 s). Emulating the new RX table on that route: 0x105 29060 frames, 0 bad checksums, exact +2 steps, no gaps over 1 s, max 1 counter strike (invalid needs 5); all seven checked messages clean. The transitions themselves are not visible in the logs (no known engine-state signal), so this is evidence, not a formal test; item 1 below still open.
- [x] Five more routes (0000000f to 00000013, 70 segments, about 62 min of driving, max 55 mph; lateral-only, the car's stock cruise was not used): RX-check emulation clean on all seven checked messages (0x105: ~204k frames, 0 bad checksums, exact +2, no gaps over 1 s); `safetyRxChecksInvalid` 0.0%; no panda faults; no 0x10B frames from the comma. Openpilot lateral active 1017 s + 237 s + 374 s (routes f, 10, 12); lane changes worked (8 on route f, 2 on route 12). Tracking at >=25 mph hands-off: median 0.18 deg, p99 1.3 deg, max 8.0 deg, 100% within 5 deg (100k samples).
- [x] Six more routes (00000014 to 00000019, 85 segments, about 82 min, max 55 mph): `safetyRxChecksInvalid` 0.0%, no panda faults, no 0x10B frames from the comma. 0x105 clean again (~247k frames, 0 bad checksums, exact +2, no gaps over 1 s); across all routes since the fix that is ~450k frames of 0x105 over ~2.5 h. Openpilot lateral active about 27 min (routes 14, 15, 17, 18), 20 lane changes completed; the car's stock cruise was engaged once (route 15, 65 s) and held until ended. Hands-off tracking at >=25 mph (routes 15, 17, 18): median 0.19 deg, p99 2.1 deg, max 7.5 deg, 100% within 5 deg.
- [x] Seventeen more routes (0000001a to 0000002a, 247 segments, about 240 min of driving, max 71 mph) analyzed in one pass: `safetyRxChecksInvalid` 0.0% except a 1.0 s start-up window on one route (the panda switching into hyundaiCanfd before every checked message has been seen; openpilot raised `controlsMismatch` for that 1 s and it cleared by itself) and one `controlsMismatch` at the very end of another route (ignition off, panda to noOutput). No panda faults, no 0x10B frames from the comma. 0x105: 718,786 frames, 0 bad checksums, 0 invalid frames, no gaps over 1 s; max counter strikes 2 (invalid needs 5); 0x1a0 has one 0xffff start-up frame per route as before. Openpilot longitudinal never used.
- [x] Highway: route 27 reached 71 mph. Stock cruise engaged once at +340 s and held for 362 s (6 min) with openpilot steering active for 403 s; the one-time alert 'Suppressing stock lane centering / Taking back steering' appeared as cruise engaged (expected fork behavior, not a fault). Hands-off tracking at >=55 mph: median 0.10 to 0.12 deg, p99 0.5 to 0.84 deg, max 3.1 deg, 100% within 5 deg (~60k samples); with light driver steering 88 to 100% within 5 deg.
- [x] Long drives: route 28 (37 min) and route 29 (30 min). 29 lane changes completed in this batch; the blind-spot warning blocked 4 lane changes ('Car Detected in Blindspot'), so blind-spot data works on the hybrid. Totals since the fix: about 6.5 h of driving, 1 + 5 + 1 = 7 stock-cruise engagements, none cancelled by the comma.
- [~] One `commIssue` event (route 18, +433 s, not engaged; CPU 62 C, 38 to 47% per core, memory 61%, thermal ok, no carState gaps over 0.1 s): cause not determined; watch for repeats. `steerTempUnavailableSilent` appears occasionally (also on manual drives).
- [~] Low-speed tight turns: alert 'Take Control - Turn Exceeds Steering Limit' (routes f, 12 and 15; `steerSaturated` events: 3 on route f, 6 on route 12, 17 in one 4 s turn on route 15) at 11 to 15 mph with command 134 to 210 deg while the measured angle lagged 25 to 40 deg behind. Hands-off tracking is weaker below 25 mph (10-25 mph: median 0.44 deg, p99 45 deg; <10 mph: p90 63 deg). Cause not yet determined (candidates: panda angle rate or jerk limits at low speed, the car's own rate limit, or the model asking for more than allowed). Not changed.
- [ ] Everything below.

## Stop conditions (turn it all off and report; do not continue the test)
Any wheel jerk, pull, or fighting you; a new or repeated alert you do not understand; cruise surging or braking unexpectedly; the screen freezing or rebooting while engaged; any panda or "communication issue" alert. Hands on the wheel and a clear road for every engagement test.

## Before every drive
- [ ] Device on the fork version (Settings > Software shows `palisade-hybrid`, commit 2F5FB8D) and booted to the normal screen; car fingerprinted (no "car unrecognized").
- [ ] Belt on, doors closed; start with cruise and lane assist off.
- [ ] Note the time of anything unusual (a rough clock time is enough).

## Drive tests (each: do it, then ask Claude to read the logs; pass criteria are what the logs must show)
1. **EV and engine transitions** (the hybrid runs on the battery only up to some speed or load, then the engine starts)
   - Do: normal town and suburban driving with several EV-to-engine and engine-to-EV transitions, first manual, then with cruise and lane assist on. Note roughly when the engine kicked in.
   - Pass: `safetyRxChecksInvalid` stays 0%; 0x105 (gas) never has a gap over 1 s and no bad checksum or counter strikes; no unexpected controlsAllowed drops; no new alerts at transitions.
2. **Longer drive (30 min or more, mixed roads, including a highway stretch)**
   - Pass: same as above for the whole route; no panda faults; no unexplained disengagements.
3. **Stock cruise cycles** (10 engage/disengage cycles: main button, set, resume, cancel knob, brake)
   - Pass: each engagement stays on until you end it; no comma 0x10B cancel frames except when you cancel; controlsAllowed follows the car's cruise state within about 1 s.
4. **Brake and gas while engaged**
   - Do: tap the brake at speed with cruise on; press the gas briefly while engaged.
   - Pass: brake ends cruise cleanly; gas shows `gasPressedOverride` and does not end lateral or fight; no stuck gas state afterwards.
5. **Steering override**
   - Do: take the wheel firmly, release it.
   - Pass: openpilot yields while you steer and resumes smoothly; tracking error is large only while you are steering.
6. **Lane changes** (3 left, 3 right, with the signal)
   - Pass: each completes; alerts normal; no wheel jerk.
7. **Stop and go** (traffic, standstill, resume)
   - Pass: cruise behavior matches the stock car; no cancels at standstill; lateral behaves at low speed (below 10 mph large errors are expected only while you steer).
8. **Door, seatbelt and blinker alerts while engaged** (do at a stop: door open, unbuckle)
   - Pass: alerts appear and engagement ends as designed.
9. **Restarts** (3 key cycles, one with the engine starting mid-drive)
   - Pass: fingerprints every time; no stale CarParams; panda reaches safety mode hyundaiCanfd each time.
10. **Optional, separate test: openpilot longitudinal** (only if wanted; never in the same drive as an unverified item)
   - Pass criteria to be written before trying it.

## Checks only Claude can do (from logs, no driving needed)
- [ ] Re-run the RX-check emulator (`analysis/phase3/rxcheck_verify.py`) on every new route; 0x105 clean, no gaps over 1 s.
- [ ] Verify the panda's gas decode against the car state directly (bits 103 to 112 vs `gasPressed`).
- [ ] Look at `controlsAllowed` vs the car's cruise state timing on every engagement.
- [x] Ran the opendbc safety suite with the repo's own coverage procedure: sanitizer pass and coverage pass both OK (12961 tests); `gcovr` reports 100% line and branch coverage for all safety files (`hyundai_canfd.h` 214/214 branches). Done on a throwaway copy with gcovr, tree-sitter and tree-sitter-c installed in a temp venv.
- [x] Mutation tests: all 237 mutants in `hyundai_canfd.h` killed; full run 2190 mutants, 2189 killed, 1 survivor (`safety.h:119`, loop bound 3U to 4U in `get_addr_check_index`). The same single survivor appears on the code from before the fix (2188 mutants, 2187 killed), so it is not caused by this change. Caveat: this server's gcc 12 lacks `-fstrict-flex-arrays=3` (used by `mutation.py`), so that flag was removed in the throwaway copy only; that flag controls a bounds check and is the likely reason the survivor is not caught here. Not run: the lint/MISRA (cppcheck) step of `test.sh`. RX-table field values are not mutated by this tool; they are covered by the explicit hybrid tests.
- [ ] Find what the stock LFA2 steering message follows (0x110 or 0xCB) from a stock-LFA2 route (not needed for the fix to work).

## Gates before proposing the fix upstream
- [ ] Items 1 to 9 above pass on at least 3 separate drives, including one 30-minute-plus drive.
- [~] Mutation tests and coverage done (see above); still open: a hybrid test route in `car/tests/routes.py` if a suitable one exists, and the lint/MISRA step on a build with a newer gcc/cppcheck.
- [ ] Someone other than the author has read `hyundai_canfd.h` and the tests (ask the sunnypilot maintainers).
- [ ] The fix is its own small PR, separate from the fingerprint PR; the fork stays thin and merges upstream regularly.
- [ ] Raw logs shared privately only (they contain VIN and GPS).

## Rollback (device, over SSH, keys in `~/.ssh/rosty_ed25519`)
1. Set the git remote `origin` back to `https://github.com/aron613/sunnypilot.git` and `UpdaterTargetBranch` to `palisade-lx3-hda2`, then signal the updater (`kill -HUP <updated pid>`), then reboot with the car off. The old firmware is re-flashed automatically.
2. Exact restore: the backup of Aron's tree (48d8fc627) is `openpilot_backup_48d8fc6.tar` (6.2 GB, sha256 807b2073ecf9f012...) kept on the server in `/data/palisade-hybrid-handoff/backups/`, no longer on the device; copy it back with scp before restoring. The old panda firmware backup (`/data/panda_fw_backup/`), the local fingerprint patch (`/data/fingerprints_local_edit.patch`) and `/data/fingerprints.py.bak` are still on the device (and copied to the same server folder). Aron's commit 48d8fc627 also stays reachable on GitHub, so the updater route (item 1) gets the same code without the tar.
3. Ask before any reboot, flash or remote change.

## Open questions
- Does 0x105 keep arriving with a valid checksum in every EV/engine state? (item 1)
- What is the real meaning of the pedal field on the hybrid (`gasPressed` flips at standstill were seen in early logs)?
- Low-speed steering saturation (see snapshot): which limit is hit, and is it the same on the gas LX3? Do not change limits without maintainer input.
- The 0x125 angle showed magnitudes up to about 510 deg in some routes; sensor wrap or calibration? Not investigated.
- Upstream: gating on the existing hybrid-gas bit (done) vs a new flag; maintainer preference.
