# Notices

Kilowatch is licensed under the GNU AGPL-3.0 (`LICENSE`).

## Launchpad

The Precondition button's car requests (`PrecondControl`: which of the car's route-conditioning
commands, their values, order, timing, keep-alive and cancel) follow paytondev's Launchpad,
https://github.com/paytondevs/gen5w-preconditioning, licensed under the GNU GPL-3.0 (added
2026-12-08). Its own README and TEMPERATURE-AND-TIMEOUT.md describe them. Earlier, Launchpad also
gave the idea of reading the conditioning indicator and the cluster's battery temperature
(`BatteryInfo`). Kilowatch's code for both is its own; the GPL-3.0 and the AGPL-3.0 allow
combining (section 13 of each).

## hkmc-chargeport-button

The Open charge port button uses the same two calls as eclipseempire's hkmc-chargeport-button,
https://github.com/eclipseempire/hkmc-chargeport-button (MIT, Copyright (c) 2026 Gregory
Taylor): the body control service's `requestChargeLockDoor(false)` and the system service's
`getGearPStatus()`. Kilowatch's code (`ChargePort`) is its own.

## canair

`notes/climate-wake-carryover.md` summarizes findings from canair's vehicle research on the 2017
Hyundai Ioniq Electric, https://github.com/philipkocanda/canair (vehicle profiles: Copyright (c)
2025-2026 The canair contributors, CC BY 4.0, https://creativecommons.org/licenses/by/4.0/),
reworded and shortened. None of its code or data is in Kilowatch.

## Images

`app/assets/car_top.png`: see `app/assets/NOTICE.md`.
