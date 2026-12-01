# ADLab SRAM Compiler

SRAM macro compiler for the ETRI 0.5 um 2P3M 5 V CMOS process (AD Lab, SeoulTech).
It generates 8-bit-word SRAM hard blocks in twelve fixed sizes: 8, 16, 32, 64 rows x
8, 16, 32 columns (no column mux, 2:1 or 4:1), built from a verified 256 x 8 SRAM bank.

## Download

**Windows 10/11 (64-bit):** download `ADLab_SRAM_Compiler_<version>_windows_exe.zip` from
**[Releases](https://github.com/j1-nam-seoultech/ADLab-SRAM_Compiler/releases)**, unzip, and run
`ADLab_SRAM_Compiler.exe`. Nothing else to install.

**Linux (x86-64, glibc 2.17 or newer, e.g. CentOS 7 and later):** download
`ADLab_SRAM_Compiler_<version>_linux_exe.tar.gz`, then

```bash
tar xzf ADLab_SRAM_Compiler_0.2.0_linux_exe.tar.gz
cd ADLab_SRAM_Compiler
./ADLab_SRAM_Compiler            # window (needs an X display)
./ADLab_SRAM_Compiler compile 16x8   # command line
```

Windows 사용자는 Releases에서 `..._windows_exe.zip`을 받아 풀고 `ADLab_SRAM_Compiler.exe`를 실행하세요.
Linux 사용자는 `..._linux_exe.tar.gz`를 풀고 `./ADLab_SRAM_Compiler`를 실행하세요. 설치할 것은 없습니다.

## User manual

**[User Manual (English, PDF)](docs/ADLab_SRAM_Compiler_User_Manual_0.2.0.pdf)** ·
**[사용 설명서 (한국어, PDF)](docs/ADLab_SRAM_Compiler_User_Manual_0.2.0_ko.pdf)** —
installation on Windows and Linux, the window, worked examples (compile in the window, the
command line, using the macro in a design: ports, timing, .lib / .lef / .gds / .cdl),
verification results and troubleshooting. Also attached to the release.

## Screenshots

Pick a size, press **Compile**; the window shows the result of that size.

| | |
|---|---|
| ![Layout tab](docs/screenshots/layout.png) | ![Section block diagram tab](docs/screenshots/sections.png) |
| **Layout** — routed macro with pin positions | **Section block diagram** — numbered sections on the layout |
| ![Slides tab](docs/screenshots/slides.png) | ![Results tab](docs/screenshots/results.png) |
| **Slides** — structure slides of the size, paged in the window (Enlarge for full screen) | **Results** — sign-off, testbenches, timing per corner and the block package |

## What it produces

For every compile: timing libraries (`.lib`, ss/tt/ff), `.lef`, a Verilog model with
`specify` timing, the final `.gds`, `.cdl`/`.spi` netlists, structured RTL and testbench,
DRC/LVS reports, a layout snapshot with pin positions, a section block diagram and
structure slides (viewable in the window).

Without Calibre the compiler signs off with its native checks: ADLab's evaluation of the
ETRI DRC deck and KLayout LVS, with a negative control (antenna needs Calibre).

## Verification

[verification/README.md](verification/README.md): all twelve sizes — ETRI Calibre DRC 0,
antenna 0, LVS CORRECT; native DRC 0, native LVS MATCH, negative control MISMATCH;
RTL / gate-level / timing-model testbenches 0 errors. Checked on a Windows PC with the
executable and with the Linux executable in an empty folder (no Calibre, no simulator).

## License and source

The executable is distributed under GPL-3.0 ([LICENSE](LICENSE)). It contains the
application's Python source files, and third-party components listed in
[THIRD_PARTY.md](THIRD_PARTY.md). Source code of the application is available on request
from AD Lab, SeoulTech (https://ad-lab-seoultech.jexone-nam.chatgpt.site).
