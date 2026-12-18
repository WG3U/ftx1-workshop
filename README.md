# WG3U FTX-1 Firmware Workshop — V13.5

**Live page:** https://wg3u.github.io/ftx1-workshop/

**Author: WG3U**

A single-page, browser-only patcher for the Yaesu FTX-1 and the SPA-1 amplifier. You load **all four** of your own original Yaesu firmware files at once — **MAIN 01-13**, **DISPLAY 01-10**, **IFDSP 01-10** and **SPA-1 CTRL 01-14**. The page checks them, applies the latest WG3U extended build (V13.5, 17 December 2026), and gives you the four finished `.SFL` files to copy into the `FTX-1` folder on the radio's microSD card. A ZIP bundle with a README is offered as an option.

**All four files are mandatory.** The bench will not build one, two or three files: the build button and every download stay disabled until all four originals are loaded and their SHA-256 values verified, and the patch function itself refuses a partial set. If any one of the four fails, nothing is released.

## What's new in V13.5

- **Full scope in MULTI:** with FULL SCOPE on, the full-screen scope stays up when you switch to the MULTI meter, including with D-TRACE active.
- **Meter peak modes:** METER PEAK (NORMAL / SHADED / NEEDLE), METER PEAK COLOR and PEAK HANG TIME (0.1–1.5 s) for bar-graph and needle meters; included in SD MENU SAVE / LOAD.
- **Refined CW decoder:** smoother speed tracking and a fix for decoder collapse on weak, fading or uneven keying.
- **Night mode saving:** Night mode (RED / GREEN) is saved immediately when selected and restores cleanly after power-off without Error 001; the LEDs auto-dim to 5% and the blue POWER lamp stays off.

## What's new in V13

- **Full Scope 3-tap cycle:** FULL SCP cycles 50/50 → 75/25 → OFF.
- **TX noise gate & downward expander + EQ graph upgrades:** full IF-DSP TX noise gate / downward expander with a live transfer curve and GR meter on the EQ GRAPH page, a 50 Hz–4 kHz frequency axis, and the mic UP/DN AGC fix.
- **Aphex-style TX audio enhancer (IF-DSP):** TX Bass Enhance (Big Bottom-style low-end boost with limiter), TX Exciter (Aural Exciter-style harmonic presence), 70 Hz TX Low Cut and TX Mic Polarity (phase invert).
- **4-mode SPA-1 fan control (`SPA-1_CTRL_V0114.SFL`):** FAN soft key cycles NORMAL / LOW / MED / HIGH; the SPA-1's temperature logic still raises the fan to HIGH when hot.
- **SWR scan overhaul:** previous (blue) vs current (yellow) sweep, MIN SWR and frequency, 1.5:1 / 2:1 / 3:1 bandwidth readouts, zoned SWR meter bar.
- **SWR audio tune tone:** live, AF GAIN-controlled tone so you can tune by ear.
- **Top status bar & MULTI meter:** live supply voltage with ANT1-style clock/voltage lettering, zoned SWR bar on the MULTI meter, TX SWR on the bottom row.
- **APRS TX band-edge clamp & MENU SAVE validation:** APRS transmit clamped to the band edges; bad or out-of-date values in a loaded MENU SAVE file are thrown out and reset to default.

Everything from V12 is still included. The page also lists WG3U's suggested audio and gate starting points with a plain-English description of each setting.

## Flashing

1. Format the microSD card in the radio, then copy all four files directly into the `FTX-1` folder (not a subfolder), keeping the exact names.
2. **Field-head pass:** FUNC → EXTENSION SETTING → SD CARD → FIRMWARE UPDATE, tick **DISPLAY, MAIN and DSP**, UPDATE, OK, wait for the automatic restart, then reset.
3. **SPA-1 pass (only with an SPA-1 connected):** FIRMWARE UPDATE again, tick **OPT** only, UPDATE, OK, wait for the restart, then reset again.
4. Never use the three-key recovery method or a #UP0 file. The first boot of V13.5 runs a full reset by itself, so save memories and settings first.

Check each file on Windows before copying:

```
certutil -hashfile FTX-1_MAIN_V0113.SFL SHA256
certutil -hashfile FTX-1_DISPLAY_V0110.SFL SHA256
certutil -hashfile FTX-1_IFDSP_V0110.SFL SHA256
certutil -hashfile SPA-1_CTRL_V0114.SFL SHA256
```

## Expected hashes (SHA-256), V13.5

The page delivers firmware only through the patcher; it offers no direct `.SFL` downloads.

| File | Original (input) | Patched V13.5 (output) | Size · output tag CRC |
|---|---|---|---|
| `FTX-1_MAIN_V0113.SFL` | `de02ce415b37ca6621ed0bac2f8e7bd63d45f3022a62868598950502ed033f5c` | `ead5fb62b706c2443291f27494434f2e315baed6c5d64997798c4a4f866e8e6c` | 4,611,836 B · MC `4E82A2FD` |
| `FTX-1_DISPLAY_V0110.SFL` | `962fda27ae2f0a0deedb039b868a545ef0f6736b686c266e19f231dbe3973bba` | `7145c81dbbd26cc371c2912554ca0b81bd92465db40658c1898ab56b5ee663a7` | 2,949,696 B · PC `17FCC605` |
| `FTX-1_IFDSP_V0110.SFL` | `477afb2ae9f8d04ed5c7f1036eb7f84e23c98593edc9458db14be6351335f3e0` | `185f3baf1f879abbb2fece0e5cceb4f436c49570cd0fffb3ad0d4d4e62d4e742` | 538,940 B · ID `3599A459` |
| `SPA-1_CTRL_V0114.SFL` | `5133a71231607819f3622b26d555edb54127b08fe16fa152b8c4c11d660c7a98` | `75d5bc4fdb3ec13bf25dd0976472c6406c0e6549bea4a6798bb59e582e7ae3c9` | 112,254 B · CR `7AEB554D` |

## Privacy and what this repo contains

- Everything runs in your browser. Your firmware files never leave your computer. There are no analytics, no cookies and no external libraries.
- **Anonymous build counter:** when the page loads, it reads the current MAIN and DISPLAY build totals from `abacus.jasoncameron.dev` (`/get/wg3u-ftx1-workshop/main` and `/display`, falling back to `/info/`) and shows them as a small BUILDS readout. After a complete four-file build passes its SHA-256 checks, and only then, it sends one bare GET each to `https://abacus.jasoncameron.dev/hit/wg3u-ftx1-workshop/main` and `/display`. They carry no file data, hashes, filenames, cookies or referrer. Like any web request, they expose your IP address to that service. If the counter is blocked or down, the readout stays hidden and the patcher works the same. The Content-Security-Policy allows that one host and blocks every other network request.
- This repository does **not** host any Yaesu firmware, original or patched. The page carries only the changed bytes (each with the original value it expects) plus the added code (new MAIN and SPA-1 S-records and a DISPLAY appendix), compressed. You must supply Yaesu's files yourself.
- Each output is accepted only if its SHA-256 exactly matches the reference build above. Otherwise nothing is released.
- `img/v13/` and `media/` hold WG3U's own radio photos and a silent screen video of the SWR scan.

## Going back to stock

Flash Yaesu's original MAIN 01-13, DISPLAY 01-10 and IFDSP 01-10 together (DISPLAY, MAIN and DSP ticked), then reset. If you loaded the V13.5 SPA-1 file, also flash the stock SPA-1 CTRL 01-14 in an OPT-only pass and reset again. Reload your saved memories and settings afterwards.

## Warnings

This is unofficial firmware, not made, approved or supported by Yaesu, and comes with no warranty. Back up your memories and settings, and keep your original files. The build widens the transmit ranges: transmit only where your licence allows.

Yaesu, FTX-1 and SPA-1 are trademarks of Yaesu Musen Co., Ltd. Aphex, Big Bottom and Aural Exciter are trademarks of their owners; the names describe the style of processing only. Not affiliated with Yaesu or Aphex.
