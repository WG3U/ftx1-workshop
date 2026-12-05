# WG3U FTX-1 Firmware Workshop

**Live page:** https://wg3u.github.io/ftx1-workshop/

**Author: WG3U**

A single-page, browser-only patcher for the Yaesu FTX-1 field head. You load your own original Yaesu **MAIN 01-13** and **DISPLAY 01-10** firmware files. The page checks them, applies the latest WG3U extended build (V12, 4 December 2026), and gives you the two finished `.SFL` files to copy into the `FTX-1` folder on the radio's microSD card. A ZIP bundle with a README is offered as an option.

## Credit

Credit to SQ9PD for the programmable buttons.

## Privacy and what this repo contains

- Everything runs in your browser. Your firmware files never leave your computer. There are no analytics, no cookies and no external libraries.
- **Anonymous build counter:** when the page loads, it reads the current MAIN and DISPLAY build totals from `abacus.jasoncameron.dev` (`/get/wg3u-ftx1-workshop/main` and `/display`, falling back to `/info/`) and shows them as a small BUILDS readout. After a build passes its SHA-256 check, and only then, it sends one bare GET to `https://abacus.jasoncameron.dev/hit/wg3u-ftx1-workshop/main` (or `/display`) to add 1. It carries no file data, hashes, filenames, cookies or referrer. Like any web request, it exposes your IP address to that service. If the counter is blocked or down, the readout stays hidden and the patcher works the same. The Content-Security-Policy allows that one host and blocks every other network request.
- This repository does **not** host any Yaesu firmware, original or patched. The page carries only the changed bytes (each with the original value it expects) plus the added code (new MAIN S-records and a DISPLAY appendix), compressed. You must supply Yaesu's files yourself.
- The output is accepted only if its SHA-256 exactly matches the reference build below. Otherwise the download stays disabled.

## Expected hashes (SHA-256), V12

The page delivers firmware only through the patcher; it offers no direct `.SFL` downloads.

| File | Original (input) | Patched (output) | Output tag CRC |
|---|---|---|---|
| `FTX-1_MAIN_V0113.SFL` | `de02ce415b37ca6621ed0bac2f8e7bd63d45f3022a62868598950502ed033f5c` | `44929541f5d4a9228a787ad3b3c27fb9e0aaa7a90484cf7784410428c0ac17e1` | `88D13A2E` |
| `FTX-1_DISPLAY_V0110.SFL` | `962fda27ae2f0a0deedb039b868a545ef0f6736b686c266e19f231dbe3973bba` | `01126d7ecdc83e5d58ed95a6e3b7669c91af33b9801145f10fdc8a073df8ee3f` | `FA5B238A` |

The V12 output includes the OPERATION SETTING scroll-past-OPTION fix, the SPA-1 Po meter fix, the MULTI meter style saved across power-off, the MULTI meter staying live in menus / the FUNC grid / WIRES-X (including the transmit rows in every mode), the EQ GRAPH WAITING badge fix, and the D-MODE key behaviour (a tap cycles CENTER / CURSOR / FIX; a long press in FIX opens the start-frequency entry; a long press in CENTER or CURSOR opens BUTTON SETUP). Flash both files the normal way, with both boxes ticked. Never use the three-key recovery method or a #UP0 file.

## Warnings

This is unofficial firmware, not made, approved or supported by Yaesu, and comes with no warranty. Back up your memories and settings, and keep your original files. The build widens the transmit ranges: transmit only where your licence allows. To go back to stock, flash Yaesu's original MAIN 01-13 and DISPLAY 01-10, then do a factory reset.

Yaesu and FTX-1 are trademarks of Yaesu Musen Co., Ltd. Not affiliated with Yaesu.
