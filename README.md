# ZS RF Lab 1.1

**Custom amateur-radio firmware for the TYT MD-UV390 Plus 10W**  
Zouboulias Solutions RF Department — Greece

[Web CPS and browser firmware updater](https://zouboulias.gr) · [Alternate site](https://zs-rf-lab-cps.marinetoffee256.chatgpt.site)

## Firmware

**For the TYT MD-UV390 Plus 10W only. Not for the 5W model.**
Five separate language builds, with the original codeplug format and a redesigned radio interface.

- Twelve-tile main menu and icon-based list submenus.
- A/B and VFO dashboards with RX/TX frequencies, active-channel focus, signal and microphone meters.
- Last-reception time, display-only battery smoothing, temperature indicator and day/night theme integration.
- Browser-based CPS and firmware updater with automatic file preparation and DFU checks.

| Firmware language | Version | Raw binary |
|---|---|---|
| Ελληνικά | GR 1.1 | [Download](./ZS_RF_Lab_EL_MD-UV390_PLUS_10W_GR_1.1.bin) |
| English | EN 1.1 | [Download](./ZS_RF_Lab_MD-UV390_PLUS_10W_EN_1.1.bin) |
| Français | FR 1.1 | [Download](./ZS_RF_Lab_MD-UV390_PLUS_10W_FR_1.1.bin) |
| Italiano | IT 1.1 | [Download](./ZS_RF_Lab_MD-UV390_PLUS_10W_IT_1.1.bin) |
| Русский | RU 1.1 | [Download](./ZS_RF_Lab_MD-UV390_PLUS_10W_RU_1.1.bin) |

Download the same files from the Web CPS if preferred. Verify downloads against [SHA256SUMS.txt](./SHA256SUMS.txt).

## Interface previews

Illustrative development renders (not photographs of the device):

![Main menu preview](./menu-preview.png)

![Submenu previews](./submenu-preview.png)

### Installation and precautions

1. Confirm the label on your radio identifies the **10W Plus** model.
2. Back up your codeplug and keep a working recovery loader and firmware.
3. Open the Web CPS in a compatible desktop Chromium browser (Chrome or Edge).
4. Select Firmware Update and the desired firmware language.
5. Follow the on-screen bootloader instructions. Keep power and USB stable throughout the update.
6. After restarting, verify the firmware version, channels and radio operation.

The Greek, English, French, Italian and Russian builds were installed and started successfully on the project owner's radio. This is not exhaustive RF qualification. Some inherited text may fall back to English. Chinese is a Web CPS interface option only, not a radio firmware build. The updater is beta. Use at your own risk.

The downloadable binaries are raw lab builds, with a blank AMBE codec region. No proprietary donor file, codec or encrypted DFU image is published here. DMR preparation requires a legally acquired compatible donor; follow the updater instructions.

## Complete corresponding source and documentation

| Build | Source archive | Release notes |
|---|---|---|
| GR 1.1 | [Greek source](./ZS_RF_Lab_GR_1.1_Step13_VFO_Themes_SOURCE.zip) | [GR notes](./GR-1.1-notes.txt) |
| EN, FR, IT, RU 1.1 | [International source](./ZS_RF_Lab_International_1.1_SOURCE.zip) | [International notes](./International-1.1-notes.txt) |
| Web CPS | [Web CPS source](./ZS_RF_Lab_Web_CPS_source.zip) | Browser-based CPS and updater |

The archives contain the corresponding project source, original license notices and build documentation. For reproducibility, see the release notes above and [SHA256SUMS.txt](./SHA256SUMS.txt).

## Credits and licensing

Based on TA8BMO All Mode  
github.com/TA8BMO/OpenGD77-TA8BMO

Based on OpenGD77 — Copyright (C) 2019–2024 OpenGD77 firmware developers.  
Copyright (C) 2026 TA8BMO. Original authors and third-party notices retained.  
Modified by Zouboulias Solutions RF Department (December 2026).

This is an independent fork, not an official release or endorsement by the upstream authors. The original licenses apply to their respective components; this firmware is strictly non-commercial. It is distributed free of charge for amateur-radio use, without warranty. Do not sell the firmware or radios with the firmware installed. D-STAR is not included.

- [OpenGD77 license](./LICENSE-OpenGD77.txt)
- [TA8BMO license](./LICENSE-TA8BMO.txt)
- [Third-party notices](./THIRD_PARTY_LICENSES.txt)

## Feedback

Please use the repository's [Issues](https://github.com/Zouboulias/ZS-RF-Lab/issues) for bugs or translation suggestions. Include the language, version and radio model, but omit personal identifiers, your codeplug and private channel data.

## Ελληνικά

Η έκδοση ZS RF Lab 1.1 είναι μια ανεξάρτητη, δωρεάν έκδοση firmware για τον TYT MD-UV390 Plus 10W, με ελληνικό μενού και τέσσερις επιπλέον γλώσσες. Η αναβάθμιση γίνεται από το [Web CPS](https://zouboulias.gr). Κράτησε αντίγραφο του codeplug πριν την εγκατάσταση. Διατίθεται αποκλειστικά για μη εμπορική ραδιοερασιτεχνική χρήση, με πλήρη αναφορά στους αρχικούς δημιουργούς.
