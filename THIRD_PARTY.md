# Third-party components in the Windows and Linux executables

| Component | License | Source |
|---|---|---|
| Python 3.12 | PSF License | https://www.python.org/downloads/source/ |
| KLayout (Python module) | GPL-3.0 | https://github.com/KLayout/klayout |
| Yosys via yowasp-yosys | ISC | https://github.com/YosysHQ/yosys, https://github.com/YoWASP/yosys |
| wasmtime-py | Apache-2.0 | https://github.com/bytecodealliance/wasmtime-py |
| NumPy | BSD-3-Clause | https://github.com/numpy/numpy |
| Pillow | MIT-CMU (HPND) | https://github.com/python-pillow/Pillow |
| python-pptx | MIT | https://github.com/scanny/python-pptx |
| lxml | BSD-3-Clause | https://github.com/lxml/lxml |
| XlsxWriter | BSD-2-Clause | https://github.com/jmcnamara/XlsxWriter |
| PyInstaller bootloader | GPL-2.0 with bootloader exception | https://github.com/pyinstaller/pyinstaller |
| Tcl/Tk | Tcl/Tk license (BSD-style) | https://www.tcl.tk |

The executable also contains material of the ETRI 0.5 um PDK used to build and check the macros.

The Linux executable additionally bundles shared libraries of its build system (CentOS 7) that the Python
modules need, such as libffi, OpenSSL, libgfortran and FreeType (their own licenses).
