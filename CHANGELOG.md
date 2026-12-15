# Changelog

> Entries tagged **[PRIVATE]** are features of the ALE employee-only version of
> tsbuddy and are not part of this public release. ALE employees can ask Brian for
> a token and use the "Employees Only" menu option to get them.

### 2026-12-14 [0.0.48]
- Bug fix: aosdl/aosup/aosga no longer fail with "Unknown or missing platform family: 'password:'" on AOS 8.10R04 and later, where `su` asks for a password. The login password is tried first; if the switch refuses it, you are asked for the su password
- Bug fix: switch passwords typed into aosdl/aosup are no longer shown on screen

### 2026-09-17 [0.0.47]
- Added AOS 8.11.162.R01 GA build data (aosga, aosup)
- Corrected OS6900 Tor GA data: Tor is not supported on 8.10R04 and remains on 8.9.94.R04

### 2026-09-09 [0.0.46]
- tslog2csv `show microcode` csv now has a column for "Secure Boot"

### 2026-09-02 [0.0.45]
- [PRIVATE] Added CMDS serial number lookup (command: ts-sn), also available from the tsbuddy menu
  - Looks up one or more serial numbers and writes the manufacturing/test history to one Markdown file per serial
  - Accepts serials typed in directly (space/comma separated) or a file with one serial per line
  - Stdlib only (no requests/beautifulsoup4); requires network access to the CMDS host (corporate network or VPN)
- [PRIVATE] Bug fix: ts-gui no longer crashes when run as a command (the URL now has a default)
- [PRIVATE] Web GUI now opens on port 80; the old port 5000 no longer responds

### 2026-05-01 [0.0.44]
- [PRIVATE] Added Web GUI to private repo (command: ts-gui)
- Added AOS compatibility for dronagiri & horsley family of switches (OS6575 & OS6370)
- Increased timeout for larger AOS images (8.10R04)
- Bug fix: HMON extraction no longer repeats on subsequent runs. Delete .extracted file to re-run. 

### 2026-04-10 [0.0.40]
- [PRIVATE] Added private version for ALE Employees (ask Brian for a token)
- Improved UX menu of AOS utilities (aosga, aosup)

### 2026-01-08 [0.0.39]
- Added AOS 8.10R04 compatibility (default image only, no choice between Secure Boot or Non Secure Boot) to AOS Upgrade Tool
- Added compatibility for OS6920 to AOS Upgrade Tool
- Removed some verbose output from extracttar

### 2025-10-15 [0.0.37]
- Added ability to download "latest" GA build, thank you @Medhi
- Added more analysis features to LogAnalyzer, thank you @NathanielOrlina
- Fixed bugs

### 2025-09-30 [0.0.34]
- LogAnalyzer no longer depends on 7zip
- LogAnalyzer supports adding multiple tech support files for analysis

### 2025-09-20 [0.0.28]
- Added LogAnalyzer v2 by @NathanielOrlina, currently depends on 7zip
- Restructured the library to accomodate imports better
- Added 'cd' as a menu option in the main tsbuddy menu

## 2025-09-18 [0.0.26]
- Added tcpdump file converter to Wireshark compatible file. Thank you @NathanielOrlina
- Fixed pandas import error (added to dependencies)
- Added help text for tkinter import error on Linux
- Added more dependencies

## 2025-08-26 [0.0.25]
- tsbuddy can now be updated from...tsbuddy 🔄
- Auto-check for latest version during menu startup, update, or skip version
- New workflow for "Get GA Build, Family, & Upgrade (aosga)"

## 2025-08-18
- Added change directory function in `tsbuddy_menu` for improved usability.
- Introduced a new extractor script to accommodate `hmon` files.
- Moved the old extractor to `ts-extract-legacy` for legacy support.

## 2025-08-08
- Added change directory feature.
- Fixed crash when extracting corrupted files; now errors are ignored.

## 2025-08-06
- Added get tech support feature.

## 2025-08-04
- Introduced interactive menu for easier navigation of `tsbuddy` features.
- Added interactive menu and CLI tool documentation to README.
- Linked CLI commands and menu options to their respective modules.
- Added this changelog section and linked it in the Table of Contents.
- Created CLI commands for common tasks: `aosup`, `aosga`, `ts-extract`, `ts-log`.

## 2025-05-30
- Initial release and documentation for tsbuddy core features and parsers.
- Added aosdl CLI documentation and usage examples.
- Added initial parsing functions for temperature and system information.
- Created CLI commands for common tasks: `aosdl`, `ts-csv`.
- Added extensibility for future parser and feature additions.
