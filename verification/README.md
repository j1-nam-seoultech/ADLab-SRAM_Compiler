# Verification of all SRAM sizes

Every size was compiled on the ADLab server and checked:

* **ETRI Calibre** DRC, antenna and LVS with the unmodified ETRI decks (`signoff/*.rep`).
* **native** checks, the sign-off on PCs without Calibre: ADLab's evaluation of the ETRI DRC
  deck (209 rule checks) and KLayout LVS with ETRI device recognition (`signoff/native_*.json`).
* **Negative control:** the native LVS again with one transistor removed from the source netlist;
  it must not match, showing that the check sees a missing device.
* **Testbenches** (Xcelium): RTL, gate-level (synthesized controller) and the delay-annotated
  timing model, writes and read-back of every address.

| Size | Words x bits | Mux | Macro (um) | ETRI DRC | ETRI antenna | ETRI LVS | native DRC | native LVS | negative control | RTL / gate / model testbench | Details |
|---|---|---|---|---:|---:|---|---:|---|---|---|---|
| SRAM_8x8 | 8 x 8 | none | 434.2 x 743.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_8x8/verification.json) |
| SRAM_16x8 | 16 x 8 | none | 434.2 x 836.2 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_16x8/verification.json) |
| SRAM_32x8 | 32 x 8 | none | 434.2 x 1015.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_32x8/verification.json) |
| SRAM_64x8 | 64 x 8 | none | 434.2 x 1367.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_64x8/verification.json) |
| SRAM_8x16 | 16 x 8 | 2:1 | 619.8 x 598.6 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_8x16/verification.json) |
| SRAM_16x16 | 32 x 8 | 2:1 | 619.8 x 691.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_16x16/verification.json) |
| SRAM_32x16 | 64 x 8 | 2:1 | 619.8 x 880.2 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_32x16/verification.json) |
| SRAM_64x16 | 128 x 8 | 2:1 | 619.8 x 1283.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_64x16/verification.json) |
| SRAM_8x32 | 32 x 8 | 4:1 | 991.0 x 386.2 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_8x32/verification.json) |
| SRAM_16x32 | 64 x 8 | 4:1 | 991.0 x 472.6 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_16x32/verification.json) |
| SRAM_32x32 | 128 x 8 | 4:1 | 991.0 x 645.4 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_32x32/verification.json) |
| SRAM_64x32 | 256 x 8 | 4:1 | 991.0 x 991.0 | 0 | 0 | CORRECT | 0 | MATCH | MISMATCH | 0 err / 0 err / 0 err | [json](SRAM_64x32/verification.json) |

SRAM_64x32 with the 28-pad frame (chip): ETRI DRC 0, antenna 0, LVS CORRECT.

## Windows PC check (2026-12-01)

On a Windows PC, both with Python 3.12 and with the built `ADLab_SRAM_Compiler.exe` (no Python):
`compile 8x32` (built from the verified 64x32 design on the PC: synthesis with yowasp-yosys,
native LVS MATCH 1388/1388 devices, negative control MISMATCH, native DRC 0) and `compile 16x8`
(macro signed off on the ADLab server, re-checked on the PC: native LVS MATCH, DRC 0) completed;
the window, slides and section diagrams work.

## Contents of this folder

- `SRAM_RxC/verification.json`: results of that size (sign-off summaries, testbench counts, view checks).
- `SRAM_RxC/signoff/`: ETRI Calibre DRC, antenna and LVS reports, native DRC / LVS / negative-control results.
- GDS and other large outputs are not included; the verification scripts are not published.

Compiled with ADLab SRAM Compiler 0.2.0 on the ADLab server, 2026-11-30 / 12-01.
