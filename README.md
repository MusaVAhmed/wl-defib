![wl-defib](assets/wl-defib-logo.png)

# broadcom-sta stall recovery ("Road C")

Self-healing for the abandoned proprietary `wl` driver (broadcom-sta
6.30.223.271) on BCM4360 and friends — chips brcmfmac will never support
(no fullmac firmware exists; see Launchpad #2139532).

## The problem
The closed core (`wlc_hybrid.o`) can wedge: ioctls return errors and TX
freezes while the link stays nominally "up". Observed in the wild
2026-08-16: 11 hours of TLS handshake timeouts with the interface up the
whole time. The driver is unmaintained; nobody is going to fix the wedge.

## The insight
The driver is a hybrid: a 7MB closed blob wrapped in ~700KB of open C that
is compiled from source on every install. Everything needed to detect and
clear a wedge already crosses that open boundary:
- the blob calls the open `wl_linux_watchdog()` ~1/s and hands it fresh
  TX/RX counters (a free 1Hz stall sensor)
- NetworkManager polls tx-power every few seconds through the open
  cfg80211 glue (a free health probe — the error spam becomes the sensor)
- `wl_down()`/`wl_up()` in open code drive the closed core through its own
  public restart cycle (the medicine, already written, lock-disciplined,
  bounded waits)

## What the patch does (157→200 lines, 3 files, open code only)
Two detectors → one rate-limited recovery:
- watchdog sensor: TX queue flow-control-stopped + counters frozen for 30
  consecutive ticks → recovery
- ioctl sensor: 12 consecutive cfg80211-visible ioctl failures while up →
  recovery
- recovery: workqueue task under WL_LOCK does wl_down()+wl_up(); max one
  per 60s; never re-entered. Cost: one re-association (~5-10s) instead of
  an indefinite silent outage.
- `rc_force` module param: fire the recovery path on demand (testing/ops)
- `RECOVERY ESCALATE` log line after 3 ineffective recoveries — stable
  string for a userspace tier-2 (module reload; contrib/ unit included)

## Status
- [x] compiles + links against the closed blob, kernel 6.8.0-55
- [ ] Phase 1-3 rig validation (see TESTING.md) — NOT yet load-tested.
      Do not deploy on a host you can't physically reach.

## Apply
    cd /usr/src/broadcom-sta-6.30.223.271 && patch -p1 < stall-recovery.patch
    dkms build -m broadcom-sta -v 6.30.223.271 && dkms install ...
