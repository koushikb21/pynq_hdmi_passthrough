
---

# PYNQ HDMI Passthrough

![Hackathon](https://img.shields.io/badge/Hackathon-ChipIn%20C2S%202025-blue) ![Vivado](https://img.shields.io/badge/Vivado-2025.1-orange) ![License](https://img.shields.io/badge/License-MIT-green)

---

## Overview

This project was developed for the **ChipIn C2S Hackathon 2025**, with the challenge: **Real-Time HDMI Image Processing**.

The goal was to perform real-time HDMI image processing on the **PYNQ-Z2 FPGA board**. While the ultimate aim was to implement image processing effects, the team successfully implemented a **working HDMI passthrough**, demonstrating real-time video forwarding through the FPGA.

> **Note:** The repository **does not include the full Vivado project**. It contains the scripts, IPs, block design, HDL sources, and constraints needed to **recreate the project in Vivado**.

---

## Features

* Real-time HDMI passthrough on PYNQ-Z2
* FPGA-based implementation using Vivado block design
* Fully reproducible via `build.tcl`

---

## Folder Structure

```
pynq_hdmi_passthrough/
├── images/
│   └── block_design.png
├── build.tcl                 # TCL script to recreate the Vivado project
├── ip_repo/
│   └── PYNQ-master/          # PYNQ IP repository
├── srcs/
│   ├── bd/design_1.bd        # Block design
│   ├── hdl/                  # HDL source files
│   └── constraints/PYNQ-Z2 v1.0.xdc  # Constraints
└── README.md

```

---

## Hackathon Context

* **Event:** ChipIn C2S Hackathon 2025
* **Problem Statement:** Real-Time HDMI Image Processing
* **Achievement:** Implemented HDMI passthrough successfully
* **Next Steps (Planned):** Add image processing effects such as filters, edge detection, and transformations

---

## Team & Contribution

* **Team Name:** Bitstream Bandits
* **Soujit Chel (Team Lead):** Verilog HDL Coding, Verification
* **Koushik Bhattacharya:** FPGA Design, Block Design
* **Aryan Patra:** Block Design, Vivado Scripting

> Hackathon project developed as part of **ChipIn C2S Hackathon 2025**


---
## Block Design

The block design of the HDMI passthrough system:
![PYNQ-Z2 HDMI Passthrough Block Design](images/block_design.png)

---
## Output Preview

The real-time HDMI output captured from the PYNQ-Z2 board:
![HDMI Passthrough Output](images/display.jpg)
> Image captured directly from the HDMI output using a camera.

---
## Getting Started

### Requirements

* **Vivado 2025.1 (64-bit)**
* **PYNQ-Z2 board**
* Python + PYNQ libraries (optional, if deploying on board)

### Setup

1. Clone the repository:

```bash
git clone https://github.com/koushikb21/pynq_hdmi_passthrough.git
```

2. Open Vivado and run the `build.tcl` script to recreate the project:

```tcl
source build.tcl
```

3. Generate the bitstream and export hardware for PYNQ deployment.

---

## Usage

1. Connect HDMI input and output to the PYNQ-Z2 board
2. Load the generated bitstream onto the board
3. HDMI passthrough will forward the input to output in real-time

---

## References

* [Hackster.io PYNQ HDMI Passthrough Project](https://www.hackster.io/s91143621027/pynq-z2-hdmi-usage-2-hdmi-passthrough-227599)

---

## License

MIT License – see LICENSE file for details

---


