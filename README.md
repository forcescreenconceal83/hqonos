> 📊 **free trading signals — daily picks** · [daily picks](https://194-242-56-10.sslip.io/m/gh)

<p><a href="https://www.opensourcesdrlab.com"><img src="images/OpenSourceSDRLab-banner.jpg" alt="OpenSourceSDRLab" width="100%"></a></p>

# B210-Kintex-7

This repository holds the schematic, mechanical files, FPGA source project and FPGA image for the **OpenSourceSDRLab B210 Kintex-7** — a software-defined radio compatible with the USRP B210, built around the Analog Devices AD9361 RF transceiver and a Xilinx Kintex-7 FPGA.

<p align="center">
  <img src="images/B210-Kintex-7-main.jpg" alt="B210 Kintex-7" width="45%">
  <img src="images/B210-Kintex-7-angle-1.jpg" alt="B210 Kintex-7, angled view" width="45%">
</p>

## Product link

<https://opensourcesdrlab.com/products/b210-kintex-7>

## About the board

- RF transceiver: Analog Devices **AD9361**, 2 TX + 2 RX full duplex, 70 MHz to 6 GHz, up to 56 MHz real-time bandwidth
- RF ports: TRX1, RX1, RX2 and TRX2 on SMA connectors, with the same frequency-divided RF front end as the original USRP B210
- FPGA: Xilinx **Kintex-7 XC7K325T**, replacing the Spartan-6 found on the original B210; the FPGA project targets **Vivado 2024.1**
- Host interface: **USB 3.0 Type-C** via a Cypress/Infineon CYUSB3014 (FX3) controller
- Timing: external **10 MHz** and **PPS** inputs (MMCX) plus an **onboard GPS module** (MMCX antenna input); the GPSDO slot from the original B210 has been removed
- Size: 70 × 97 × 11.5 mm
- Software: runs with the Ettus Research **UHD** driver and UHD-based applications (GNU Radio, SDRangel, Gqrx and others). The board requires its own FPGA image, `usrp_b210_fpga.bin`, available from this repository's Releases — the stock Ettus image will not run on it.

## Quick start

1. Install UHD from Ettus Research (the Windows installer, or the `uhd-host` package on Ubuntu) and download its standard images.
2. Swap the `usrp_b210_fpga.bin` in the UHD images folder for the file from the [Releases](../../releases) page.
3. Plug the board into a USB 3.0 port and run `uhd_find_devices` and `uhd_usrp_probe`.

The full procedure is described in the **[Quick Start Guide](docs/Quick-Start-Guide.md)** ([PDF](docs/Quick-Start-Guide.pdf)).

## User manual

For the complete user manual — covering Windows and Ubuntu setup, SDRangel, URH, GNU Radio, SDR# and Gqrx — see our blog: <https://blog.opensourcesdrlab.com/archives/kintex-7-usrp-b210-user-manual>

## Repository layout

| Path | Contents |
|---|---|
| `hardware/B210-Kintex-7_Schematic.pdf` | Board schematic, revision V2.1 (PDF) |
| `hardware/mechanical/` | Board outline (DWG) and 3D model (STEP) |
| `fpga/` | Vivado 2024.1 project for the FPGA image (`B210_Project_Firmwire.xpr`), based on the Ettus Research USRP B200/B210 FPGA design |
| `examples/gnuradio/` | Example GNU Radio Companion flowgraphs |
| `docs/` | Quick Start Guide (Markdown and PDF) |
| `images/` | Product photos |

## Downloads (Releases)

Large and prebuilt files live on the [Releases](../../releases) page rather than in the repository itself:

| File | Contents |
|---|---|
| `B210-Kintex-7_FPGA-image_Vivado2024.1.zip` | `usrp_b210_fpga.bin` for this board (FPGA image V2.0, built 2026-10-22 from `fpga/`) |
| `SHA256SUMS.txt` | SHA-256 checksums of the files above |

Verify a download with `shasum -a 256 -c SHA256SUMS.txt` (macOS / Linux) or `certutil -hashfile <file> SHA256` (Windows).

## Licence
Files created by OpenSourceSDRLab are released under the [Apache License 2.0](LICENSE). The FPGA design in `fpga/` is derived from the Ettus Research USRP FPGA code in UHD and remains under the GNU LGPL v3 ([fpga/LICENSE.md](fpga/LICENSE.md)); Xilinx IP configuration files remain under Xilinx/AMD terms. See [NOTICE.md](NOTICE.md) for the file-by-file list.

## Support

- Email: support@opensourcesdrlab.com
- Forum: <https://forum.opensourcesdrlab.com>
- Discord: <https://discord.gg/nnxY6DkmvT>
- Blog and user manuals: <https://blog.opensourcesdrlab.com>

---
<sub>© 2026 OpenSourceSDRLab. All rights reserved. · <a href="https://www.opensourcesdrlab.com">www.opensourcesdrlab.com</a></sub>


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
