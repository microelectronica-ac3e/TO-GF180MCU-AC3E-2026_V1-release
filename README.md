# UTFSM GF180 Mixed-Domain Test Chip: tapeout V1, released layout

The layout submitted to the wafer.space GF180MCU Run 3 by AC3E (Universidad Técnica Federico Santa María, Chile).
This repository holds only what a submission needs: the layout, attached to a release, and its checksums. The design
sources stay in the project's private repository.

| | |
|---|---|
| Chip | mixed-signal test chip: a CROC RISC-V microcontroller subsystem and a three-phase DC-DC buck converter with time-domain control |
| Process | GlobalFoundries GF180MCU (`gf180mcuD`), open-source PDK |
| Run | wafer.space GF180MCU Run 3, shuttle `G803`, half-width slot `0p5x1` (1936 × 5122 µm), platform project `PE25` |
| Top cell | `chip_top` |

## Releases

Each submission is one release; its layout is an asset of the release, never a file of the repository. Download it
from the release page, or with `gh release download <tag> -R microelectronica-ac3e/TO-GF180MCU-AC3E-2026_V1-release`.

| Release | Asset | Layout (`chip_top.gds`, uncompressed) |
|---|---|---|
| `v1-sub1` | `chip_top.gds.gz`, 25 415 967 bytes, SHA-256 `bd40a9c4ee9334857bb9323ac47e4d6112ca3765c85f7ebd2718fe0c89fdea4e` | 149 078 442 bytes, SHA-256 `749bdb1657be24d9957a6e5fc5f46305663576834d1be8a1e13498f8c024fa57` |
| `v1-sub2` | `chip_top.gds.gz`, 29 648 813 bytes, SHA-256 `b798764394b449b510764cc2a6f7a816be6c1f1d263573af0f203dd11528ab2e` | 174 250 358 bytes, SHA-256 `3fbd24d7a2d247065ec2c9832b214e7617a24ff7cafc3e641d24f346e36e854a` |

Check a download: `sha256sum chip_top.gds.gz`, then `gunzip -k chip_top.gds.gz` and `sha256sum chip_top.gds`.

## Checks passed before the submission

wafer.space's precheck (`wafer-space/gf180mcu-precheck`, slot `0p5x1`) on each release's layout, before it was submitted:

- `v1-sub2`: precheck `f4fd988` with its PDK (`1851992`): density, zero-area polygons, antenna and KLayout DRC clear.
  Magic DRC reports 105 081 markers (105 051 of them the slot rules new in that PDK's Magic deck), which do not fail
  the precheck.
- `v1-sub1`: precheck `2b68a0b` with the project's PDK (`2fdf40d`) and with the precheck's own (`90e033b`): density,
  zero-area polygons, antenna and KLayout DRC clear. Magic DRC reports 36 markers, which do not fail the precheck.

## License

The project's own work is proprietary, All Rights Reserved: see [`LICENSE`](LICENSE). The layout also contains
third-party cells under their own licenses: see [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).
