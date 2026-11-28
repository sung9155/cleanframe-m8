# Samsung Smart Monitor M8 — CleanFrame mod notes

This repo is a fork of [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame)
adapted and installed on a **Samsung Smart Monitor M8** (model `LS32BM80PUKXKR`,
internal `22_PONTUSM_SMT`, Tizen 6.5, armv7, firmware `T-PTMWWC-1720.7`).

App identity: package `nClrkHome1`, app id `nClrkHome1.FrameHome`.

## Changes made for this device

- **List layout is the default** (`layout:'list'`, Dock layout option hidden).
  Dock tiles don't paint their text labels on this Tizen 6.5 webkit (nested
  transform/compositing bug); the list layout renders names correctly.
- **Colored native app icons + names** preferred over the curated monochrome
  marks (`appMark` only falls back to the mark when no native icon exists).
  `refreshCatalog()` runs at startup so installed apps are discovered
  automatically. YouTube ships a bundled `assets/icons/youtube-color.svg`
  because the device's native YouTube icon is a placeholder.
- **Apple Music removed** from `PRIMARY_APPS` (not installed here).
- **Glass focus corner fix** in `style.css` (mask-based; this webkit doesn't
  clip bottom corners with `overflow:hidden`+`border-radius`, and
  `translateZ(0)` broke plate position).
- **Focus glide shortened** `--t: 180ms → 110ms` for snappier remote response
  on the 4K panel.
- **Home utility row** = `All apps / Settings / Samsung Home`.
  - **Samsung Home shortcut** added (`utils()` + `utilAction` → `FrameDevice.home`,
    launches `com.samsung.tv.csfs`) so you can reach Samsung's Home now that the
    physical Home button opens this launcher.
  - **Art Mode removed**: every art/ambient app on this monitor
    (`org.tizen.art-app`, `com.samsung.tv.coba.art`, `com.samsung.tv.home.art`,
    `com.samsung.tv.ambientfte`) fails to launch (`400`). The M8 is a monitor and
    has no working Frame-style Art Mode, so the dead button was dropped.

## Home widgets and shortcuts

- **Weather** (top caption): current conditions for a fixed city (Suwon,
  37.2636/127.0286) from Open-Meteo — no API key, no location access. Korean
  text labels (맑음/흐림/비/눈…) instead of emoji because the TV has no colour
  emoji font. Refreshes every 30 min and on window focus. Requires the
  `internet` privilege **and** `<access origin="*">` in config.xml — the privilege
  alone is not enough; without `<access>` the web app's fetch is blocked.
- **Clock / date / greeting**: 24-hour clock, Korean date (10월 24일 금요일) and a
  time-of-day greeting in the caption.
- **AirPlay** utility (`com.samsung.tv.airplay-app-2`) — launches the AirPlay
  receiver. Verified working on the M8.

## External input switching — not possible from this app

Direct HDMI / USB-C source switching cannot be done from the `.wgt` launcher on
the M8: the source apps (`org.tizen.SMSourceAPP`, `com.samsung.tv.coba.pconscreen`,
`org.tizen.UsbSyncDisplay`, …) refuse a plain launch (`400`), there is no external-input
web API and no callable app-control operation, and the only page-jump path
(`com.samsung.tv.csfs` `switch_page`) lives inside compiled binaries behind
system privilege. The M8 is a consumer monitor; this is a platform limitation,
not a code one. Reach external inputs through the **Samsung Home** shortcut (its
source/connection list) instead; AirPlay has its own working tile.

## Home-button / power-on binding (native)

`scripts/native-home/` binds the physical **Home button** and **power-on** to
this launcher. It runs a small .NET helper (`Control.cs`) as the SDK user
(UID 901) through the documented package-name command workaround, over the
existing SDB developer connection — no root. The helper sets, with readback
verification and auto-rollback on failure:

- Home app-control operation (`.../operation/main`) → `nClrkHome1.FrameHome`
- `db/appfw/home_appid` → `nClrkHome1.FrameHome`
- `db/menu/smart_hub/ontvsetting/auto_start` → `1`

**M8 adaptations vs upstream:** the helper's platform guard checks
`/etc/os-release` at runtime (requires `ID=tizen` with readable `BUILD_ID` and
`VERSION_ID`) plus a 32-bit ARM / SDK UID 901 assertion, and pre-flights the
setter libraries and symbols before any write, so it fails cleanly instead of
hardcoding one firmware build. The helper is compiled for **netcoreapp3.1** (the
newest .NET runtime present on the M8 is 3.1.3 — there is no .NET 6). Shell
scripts must use LF line endings.

**Verified on-device (2026-10-24):** Home button returns to the launcher, and a
full power-off → power-on boots straight into the launcher.

Device-specific material (device IP/DUID, signing certificate, the compiled
helper binary, and the `original.json` rollback baseline) is intentionally
**not** committed. The working rollback kit lives outside the repo; to revert
the Home binding back to Samsung defaults run its `restore.py restore`.
