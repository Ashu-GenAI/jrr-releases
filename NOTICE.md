# Third-party software in JRR downloads

These parts are not JRR's own code. Each stays under its own licence and none has been modified. Full texts: `runtime/python/LICENSE.txt`, the `licenses/` folder, and inside each wheel in `runtime/wheels` (`*.dist-info`).

| Component | Version | Licence |
|---|---|---|
| Python (CPython), portable Windows build by python-build-standalone (Astral; build scripts MPL-2.0) | 3.12 | PSF License v2 |
| OpenSSL (libcrypto, libssl) | 3.5 | Apache License 2.0 (`licenses/LICENSE.openssl-3.txt`) |
| libffi | 3.x | MIT |
| SQLite | bundled | Public domain |
| zlib | bundled | zlib License |
| bzip2 | 1.0.8 | BSD-style (bzip2 licence) |
| liblzma (xz) | bundled | Public domain / 0BSD |
| mpdecimal | bundled | BSD-2-Clause (see `licenses/LICENSE.cpython-bundled-libs.rst`) |
| Expat | bundled | MIT |
| pip | 26.3.1 | MIT (vendored libraries: see pip's dist-info) |
| pypdf | 7.4.2 | BSD-3-Clause |
| certifi | 2026.11.20 | MPL-2.0 (source: the wheel itself and https://github.com/certifi/python-certifi) |
| keyring | 25.7.0 | MIT |
| jaraco.classes / jaraco.context / jaraco.functools | 3.4.0 / 6.1.2 / 4.6.0 | MIT |
| more-itertools | 11.2.1 | MIT |
| pywin32-ctypes | 0.2.3 | BSD-3-Clause |

Microsoft Visual C++ runtime (`vcruntime140.dll`, `vcruntime140_1.dll`) is Microsoft Distributable Code (see "Additional Conditions for this Windows binary build" in `runtime/python/LICENSE.txt`). Use it only as part of this program. Do not modify it, remove its notices, or use it on non-Microsoft platforms.

"Python" is a trademark of the Python Software Foundation. JRR is not affiliated with the PSF.
