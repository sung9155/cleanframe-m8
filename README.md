# CleanFrame for Samsung Smart Monitor M8

A quieter home screen for the **Samsung Smart Monitor M8**. Your apps, a photograph, the time and the weather, with an interface made for the TV remote.

![CleanFrame browser preview using the bundled Manrope font](docs/images/cleanframe-dock.jpg)

*Browser preview. On the M8 the launcher defaults to the List layout (see below).*

This is a fork of [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame) — originally built for the Samsung The Frame TV — adapted and installed on a **Samsung Smart Monitor M8** (`LS32BM80PUKXKR`, internal `22_PONTUSM_SMT`, Tizen 6.5, armv7, firmware `T-PTMWWC-1720.7`). The full list of device-specific changes is in **[docs/M8-MOD.md](docs/M8-MOD.md)**.

**Use it at your own risk.** The work has gone into making it run well on one specific M8. Very little has gone into portability: the setup scripts reflect that computer, monitor and firmware, so expect to adapt them and test on your own hardware. Forking this and building on top of it — ideally with a coding agent that can help you understand and adapt the setup — is the intended path. Native Home/startup changes need particular care; the setup guide covers the risks and recovery steps.

## What's different on the M8

The M8 is a consumer monitor, not a Frame TV, and runs an older Tizen 6.5 webkit (Chromium 85). This fork adapts to that:

- **List layout is the default.** Dock tiles don't paint their text labels on this webkit; the List layout renders names correctly. (Dock is hidden, not removed.)
- **Coloured native app icons + names**, discovered automatically at startup (`refreshCatalog()`), instead of the curated monochrome marks.
- **Weather, clock/date/greeting** in the caption — current conditions from Open-Meteo (no API key, no location access), Korean labels because the panel has no colour-emoji font.
- **AirPlay** tile (verified working) and a **Samsung Home** shortcut to reach Samsung's own home — and, through it, the external-input/source list.
- **No Art Mode and no direct HDMI/USB-C switching** — both are platform limitations on the M8 (the art and source apps refuse to launch), not something the launcher can work around. See [docs/M8-MOD.md](docs/M8-MOD.md).

## Try the interface

You need Node.js 22+ and Python 3.10+ to run the browser preview.

```sh
git clone https://github.com/sung9155/cleanframe-m8.git
cd cleanframe-m8
npm ci
npm run dev:public
```

Open [localhost:4795/home/](http://localhost:4795/home/). Use the arrow keys, Enter and Escape, or click the controls. App launches and Samsung screens require the monitor; the preview reports that limitation when you select them. The public preview uses the included Manrope, Geist and Newsreader fonts.

## What you can change

- Choose a List or Dock layout, with icons, names or both (List is the M8 default).
- Use a photograph, light or dark background, with a simple clock.
- Adjust typography, focus and glass materials through the same Settings interface.
- Choose and reorder Home apps; discover installed apps on the monitor.
- Select from the bundled wallpapers and save your preferences locally.

The glass and blur are rendered ahead of time. The monitor loads the finished images and uses transforms and opacity for focus feedback — the live blur and pixel analysis stay off the device animation path.

## Use a coding agent

Open this repo in a local coding agent and give it a bounded change:

```text
Read AGENTS.md, docs/development.md and docs/interaction-behaviour.md.
Help me adapt CleanFrame for my Samsung Smart Monitor M8. Start with the
public-font browser preview. My first change is: <describe one change>.
Preserve remote navigation, saved preferences and the ES5 runtime.
Run the source checks and relevant browser checks. Show the result.
This task is browser-only: do not connect to the monitor, sign or install
a package, or change Home/startup settings.
```

See [working with an agent](docs/for-agents.md) for the device setup prompt and the distinction between UI work, app installation and native Home changes. An agent needs local computer access for device work; a hosted chat cannot reach your monitor merely by reading this repo.

## Put it on the monitor

Use the staged [setup guide](docs/agent-tv-setup-guide.md) to understand the process and adapt it to your unit. It covers Developer Mode, official Samsung tools, your own certificates and app identity, installation, visible checks and recovery. The M8's Developer Mode entry differs from a TV's: enter `12345` from **Apps → App Settings** (the number pad in the SmartThings remote), set the host PC IP, then restart.

The signing and device scripts are specific to one setup. Your agent will need to adapt the paths, signing profile, identity checks and installed-app IDs, then verify each stage with you. Installing the app and binding the physical Home button are separate steps.

| Area | Evidence and limits |
| --- | --- |
| Reference hardware | Samsung Smart Monitor M8 `LS32BM80PUKXKR` (`22_PONTUSM_SMT`), Tizen 6.5, armv7 (32-bit ARM), firmware `T-PTMWWC-1720.7`, panel 3840×2160 |
| App installation | Signed install + launch verified via `vd_appinstall` / `was_execute`. App identity: package `nClrkHome1`, app id `nClrkHome1.FrameHome`. |
| Home + power-on | Verified 2026-10-24: physical Home button returns to the launcher, and a full power-off → power-on boots straight into it. |
| Native binding | `scripts/native-home/` sets Home/startup via a guarded .NET helper as SDK UID 901 (no root), with readback verification and auto-rollback. Undocumented and optional; it can fail after firmware changes. Keep a recovery baseline first. |
| Other devices | No compatibility claim. This is Tizen source adapted to one M8; other models, firmwares and platforms need their own testing. |

The detailed [device record](docs/tv-status.md) separates observed results from SDK responses.

## Develop and check

```sh
npm run check
npx playwright install chromium
CLEANFRAME_PUBLIC_FONTS=1 npm run check:browser
npm run check:public
npm run export:public
```

The browser checks use isolated Chromium profiles and a loopback preview; they never contact the monitor. The public export creates `dist/CleanFrame-public-unsigned.wgt` with public fonts and notices. It needs your own identity and signing before installation, and does not certify asset redistribution rights or device compatibility.

| Location | Purpose |
| --- | --- |
| `app/` | Current packaged UI and runtime assets |
| `scripts/` | Preview, validation, asset generation, reference device tools and `native-home/` |
| [docs/M8-MOD.md](docs/M8-MOD.md) | Everything changed for the M8, and the platform limits found |
| [Development](docs/development.md) / [testing](docs/testing.md) | Runtime map, preferences, checks and device boundaries |
| [Assets](docs/assets.md) / [third-party notices](THIRD_PARTY_NOTICES.md) | Rendering recipes, font separation and asset provenance |
| `.local/`, `dist/` | Ignored private setup, recovery data, generated files and packages |

## Contribute

Fork it, experiment and build something that suits your monitor. If you find a useful fix or improve the setup instructions, contributions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) before a larger change. Reports should include model, firmware and the observed result, with private identifiers (DUID, serial, IP) removed.

## Licence and credits

Built on [nthnclrk/CleanFrame](https://github.com/nthnclrk/CleanFrame). CleanFrame's original code and documentation use the [MIT licence](LICENSE). Fonts, photographs and logos retain their own terms; read [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). Paid Pangram font binaries are excluded from Git and public exports — keep personal builds that include them separate from public downloads.

CleanFrame is an independent project with no Samsung or streaming-service affiliation.
