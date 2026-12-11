# ssdFW

SSD firmware work by **Chung-Wei Lan**: storage protocols, power-loss correctness, verification, and silicon.
Each project lives in its own repository, named for what it is. This page links them together.

## Projects

| Repository | What it is | Status |
|---|---|---|
| [nandseq-p](https://github.com/Jhongwe1/nandseq-p) | A programmable protocol sequencer ASIC for Tiny Tapeout (IHP 130 nm, 8×4 tiles). Small deterministic cores ("lanes") run programs loaded by a host to drive serial protocols and NAND-flash interface timing. | In progress |

Repositories that will be linked here when they go public: an SSD firmware written from scratch in C11 (NVMe front end, FTL, sudden-power-off recovery), and a dataset of NVMe atomic-write declarations.

## Upstream contributions

Merged pull requests as of 2026-12-11. Each link opens the live list.

| Project | What it is | Merged |
|---|---|---|
| [DMTF/spdm-emu](https://github.com/DMTF/spdm-emu/pulls?q=is%3Apr+is%3Amerged+author%3AJhongwe1) | SPDM requester and responder emulator | 18 |
| [DMTF/libspdm](https://github.com/DMTF/libspdm/pulls?q=is%3Apr+is%3Amerged+author%3AJhongwe1) | SPDM library: device authentication, firmware measurements, secure sessions | 8 |
| [DMTF/SPDM-Responder-Validator](https://github.com/DMTF/SPDM-Responder-Validator/pulls?q=is%3Apr+is%3Amerged+author%3AJhongwe1) | SPDM responder conformance tests | 4 |
| [DMTF/spdm-dump](https://github.com/DMTF/spdm-dump/pulls?q=is%3Apr+is%3Amerged+author%3AJhongwe1) | SPDM message decoder | 2 |

SPDM is the DMTF protocol a host uses to authenticate a device, such as an SSD, and to read measurements of its firmware.

## Contact

GitHub: [@Jhongwe1](https://github.com/Jhongwe1)
