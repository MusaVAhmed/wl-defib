# Rig test protocol

Hardware: any PC + Fenvi FV-T919 (identical BCM4360 14e4:43a0 silicon, ~$30).
Never test on a host you can only reach over the card under test.

## Phase 1 — recovery path (on demand, day one)
1. Build patched module, load on rig, associate, start `ping -i1 gateway`.
2. `echo 1 | sudo tee /sys/module/wl/parameters/rc_force`
3. Expect in dmesg, within ~1s: `RECOVERY requested: manual trigger (rc_force)`
   then `RECOVERY: core wedged, cycling wl_down/wl_up (recovery #1 since load)`.
4. PASS: link re-associates, ping resumes within ~15s, no oops, no leaked
   callbacks (`grep -c . /proc/interrupts` stable across 10 cycles).
5. Repeat 10x. Then repeat under load (iperf3 saturation) 10x.

## Phase 2 — rate limiting & escalation
1. Force twice within 60s: second must be silently ignored (one recovery only).
2. Simulate ineffectiveness: force 3 recoveries ≥60s apart with the AP's radio
   off (health never restores). Expect `RECOVERY ESCALATE` on the third.
3. With contrib/wl-tier2-watchdog.service enabled, confirm the module reloads.

## Phase 3 — detectors (patience phase)
1. Leave rig running weeks with traffic; wait for a natural wedge (or induce:
   RF chamber tricks, AP channel flapping, suspend/resume cycling).
2. PASS: wedge is detected by either sensor and cleared without human touch;
   journal shows which sensor fired and time-to-recovery.

## Exit criteria to propose upstream (Nurozen/broadcom-sta-6.17 etc.)
- 25+ clean forced recoveries across ≥2 kernel versions
- ≥1 natural wedge caught and cleared
- zero regressions in normal operation over ≥2 weeks
