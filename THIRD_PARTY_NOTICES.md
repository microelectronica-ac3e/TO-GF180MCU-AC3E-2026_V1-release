# Third-party notices

The project's own work is proprietary (All Rights Reserved; see [`LICENSE`](LICENSE)). The released layout also
contains the components below, which are not the project's own work and keep their original licenses.

| Component | In the layout | License | Source |
|---|---|---|---|
| GF180MCU PDK cells: I/O pad cells (`gf180mcu_fd_io`), standard cells (`gf180mcu_fd_sc_mcu7t5v0`, `gf180mcu_fd_sc_mcu9t5v0`) and fill | pad ring, digital logic, fill | Apache-2.0 | [google/gf180mcu-pdk](https://github.com/google/gf180mcu-pdk), through [open_pdks](https://github.com/RTimothyEdwards/open_pdks) |
| wafer.space ID macros (QR code, shuttle ID, project ID, marker, logo) and the GF180MCU project template | required on every die of the run | Apache-2.0 | [wafer-space/gf180mcu-project-template](https://github.com/wafer-space/gf180mcu-project-template) |
| CROC SoC (pulp-platform/croc, as forked in auselia/manquehue_chip), with its vendored PULP IPs, implemented as a layout | the microcontroller subsystem | SHL-0.51 (ETH Zurich and University of Bologna); vendored IPs under their own SPDX headers | [pulp-platform/croc](https://github.com/pulp-platform/croc) |

The layout was produced with open-source tools (LibreLane, KLayout, Magic, OpenROAD and others), each under its own
license; their outputs that reproduce PDK cells carry the PDK's terms.
