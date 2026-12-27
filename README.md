# Pallavi Behura — Digital Hardware & RTL Design Portfolio

An engineering portfolio focused on **VLSI / RTL design, SystemVerilog verification, computer architecture, DSP accelerators and AI/ML hardware**.

**Live website:** https://pallavibehurageek-cyber.github.io/pallavi-portfolio/  
**GitHub profile:** https://github.com/pallavibehurageek-cyber  
**LinkedIn:** https://www.linkedin.com/in/pallavi-behura-547329214/

## Portfolio structure

The website is organised around:
1. About and primary technical interests
2. Selected engineering projects, with architecture and validation notes
3. Design workflow and implementation/PPA focus
4. Technical toolkit
5. Engineering experience
6. Technical programmes, poster presentation and other ECE projects

## Selected projects

### 1. Continuous-Flow 4096-Point FFT / IFFT Accelerator
A ROM-free, conflict-free radix-16³ architecture exploring occupancy-driven clock gating, reduced-cycle CORDIC and memory word-length optimization. The repository documents 15/15 functional tests, a 19.08% area reduction, 7.8% lower latency and a 54.7% power-estimate reduction at 100% occupancy against a reproduced baseline. Power values are pre-clock-tree estimates in the documented 45 nm flow.

### 2. 8×8 Weight-Stationary Systolic Array
A 64-processing-element SystemVerilog accelerator using weight-stationary dataflow. The repository documents directed self-checking tests (80/80 reported) and process-specific physical-design experiments on SkyWater 130 nm and ASAP7 7 nm, plus an IHP SG13G2 flow. The Caravel tapeout-track precheck is 8/13; tapeout approval, completed sign-off and fabrication are not claimed.

### 3. StrataSilicon — RISC-V SoC & Custom Compute Systems
A multi-design hardware project with three distinct targets: (1) a primary PicoRV32 RV32IM SoC with AXI4-Lite-to-APB, 8 KB BRAM, APB UART/DMA peripherals and an active Q4.4 4×4 single-MAC matrix engine; (2) a separate five-stage RV32IM CPU/reference SoC with forwarding, hazard detection, branch prediction and RV32M; and (3) a separate 4×4 INT8 systolic accelerator associated with the reference-system work. The DDR3 subsystem includes a round-robin multiport arbiter, tagged read-response routing, AXI4-Lite-to-128-bit MIG adapter and dedicated fixed 4×4 matrix DMA. The DMA is not a general-purpose tensor engine. UVM environments target the five-stage core and systolic accelerator, not the primary PicoRV32 SoC. Firmware and testbench collateral are included; physical DDR3 board validation and post-integration timing closure are not claimed.

[Repository](https://github.com/pallavibehurageek-cyber/RISC-V-Advanced-Microarchitecture-Systems)

### 4. AXI4-Lite PWM Peripheral
[Repository](https://github.com/pallavibehurageek-cyber/AXI4-Lite-PWM-Peripheral-RTL-UVM-Verification)  
Synthesizable Verilog peripheral with independent AW/W/B/AR/R control paths, WSTRB-aware memory-mapped registers, fixed-duty and breathing modes, sticky overflow W1C status and PWM interrupt output. The repository includes an RTL testbench and a separate UVM environment with driver, monitor, scoreboard, coverage, sequences, RAL and SVA sources. The UVM/SVA environment has not yet been compiled or run in a compatible simulator; source-level protocol behaviours requiring review are documented.

### 5. APB RAM — SystemVerilog RTL & Verification
[Repository](https://github.com/pallavibehurageek-cyber/APB-RAM-RTL-UVM-Verification)  
32-word × 32-bit APB RAM with configurable wait-state behaviour. Verification sources include stimulus/sequences, driver, monitor, scoreboard, assertions and functional coverage. An Icarus Verilog smoke-test workflow is included, but it is not evidence of a full UVM/SVA regression or sign-off.

### 6. EvoFFT — Stage-Wise Mixed-Precision FFT
Python-driven NSGA-II exploration of stage-wise FP4/FP8 FFT configurations and trade-offs among numerical quality, LUT area, power and latency.

### 7. Hessian-Guided BFP2 Quantization Accelerator
An in-progress hardware/software co-design exploring Hessian-guided weight grouping and a 2-bit block-floating-point channel-scatter datapath. Full convolution-reference equivalence and timing closure remain in progress.

### 8. MaskCore — Side-Channel-Aware CNN Accelerator
An in-progress study of arithmetic masking across weights, activations and partial sums. The repository includes protected RTL, TVLA/ADLA, second-order and timing/glitch-aware analysis collateral, plus experimental quantitative information-flow work. No physical side-channel resistance, security certification or tapeout is claimed.

## Experience

The live portfolio lists two DRDL project-internship engagements. The documented work titles and dates are shown on the website; no additional project scope is implied here.

## Languages & HDL Stack

| Layer | Languages |
|---|---|
| Hardware description | Verilog, SystemVerilog, VHDL |
| Programming | Python, C, C++, RISC-V Assembly |
| Scripting and automation | Tcl, Bash |
| Numerical / DSP computing | MATLAB, GNU Octave |

## Technical Skills & Tools

| Category | Tools and concepts |
|---|---|
| RTL and digital design | FSMs, datapaths, fixed-point arithmetic, memory-mapped registers, peripheral IP, SoC integration |
| Protocols and computer architecture | AMBA AXI4-Lite, AMBA APB, RISC-V RV32IM, MIPS32, UART, arbitration, DDR3 MIG interfaces and DMA |
| Verification | SystemVerilog testbenches, UVM-oriented components, transactions, drivers, monitors, scoreboards, SVA, functional coverage and waveform debug |
| Simulation and FPGA | AMD Xilinx Vivado, Intel Quartus Prime, Icarus Verilog, Verilator, GHDL, GTKWave, Riviera-PRO |
| ASIC synthesis and PPA | Cadence Genus, Yosys, OpenROAD, OpenSTA, OpenRAM, OpenLane 2, LibreLane, KLayout, timing, area, PPA and SAIF-based power analysis |
| DSP and AI hardware | PyTorch, Torchvision, NumPy, FFT/IFFT, CORDIC, systolic arrays, fixed-point, FP4/FP8, BFP2 and quantization |
| Scientific computing | pandas, SciPy, Matplotlib and Jupyter |
| Hardware security | Arithmetic masking, TVLA, ADLA, second-order analysis, SDF/glitch-aware evaluation and experimental QIF |
| Embedded, RF and lab | ESP32, Arduino IDE, ANSYS HFSS, Altair FEKO, DSO, logic analyzer, spectrum analyzer and VNA; OpenCV and MediaPipe |

Tools and methods are included because they appear in the project code, documentation or reports; the list does not imply equal proficiency or completed sign-off in every flow.

## Current achievement

- LeetCode contest rating: **2,012 (Knight)**, profile percentile **Top 2.51%** at the time of this update. [Contest profile](https://leetcode.com/u/secrethate_123/).

## Project accuracy notes

- 8×8 array metrics are process-specific block-level results; the Caravel tapeout-track precheck is 8/13, and the ASAP7 PDN analysis records an unresolved worst-case IR-drop issue. No tapeout approval or fabrication is claimed.
- FFT/IFFT metrics are repository-reported comparisons against a reproduced baseline under the documented 45 nm flow. Power estimates are pre-clock-tree.
- Earlier 158 MHz / +3.67 ns FPGA figures belong to a pre-DDR3 implementation baseline and are not presented as current integrated-SoC timing. DDR3 physical-board validation and post-integration timing closure are not claimed.
- APB RAM functional debug and scoreboard refinement remain ongoing.
- BFP2 full reference equivalence and timing closure remain in progress.
- MaskCore is work in progress. No physical side-channel resistance, security certification or tapeout result is claimed.
- 128-point FFT RTL is available; simulation and numerical verification remain pending.

## Implementation

Built with semantic HTML, responsive CSS and vanilla JavaScript. The site includes responsive navigation, category-based project filters, expandable project notes, coloured tool badges, and an engineering-themed purple/cyan/coral visual system. It is deployed through GitHub Pages.

To preview locally, clone the repository and open `index.html` in a browser.


## Featured Projects

- [MaskCore — Side-Channel-Aware CNN Accelerator](https://github.com/pallavibehurageek-cyber/MaskCore-CNN-Accelerator)
- [ReRAM-CIM-LGC — FP2 Differential 2T2R Accelerator](https://github.com/pallavibehurageek-cyber/FP2-2T2R-ReRAM-CIM-LGC)
- [4096-Point FFT/IFFT Accelerator](https://github.com/pallavibehurageek-cyber/Jointly-Optimized-Continuous-Flow-4096-Point-FFT-IFFT-Accelerator)
- [StrataSilicon — RISC-V SoC & Custom Compute](https://github.com/pallavibehurageek-cyber/StrataSilicon)
- [Hessian-Guided BFP2 Accelerator](https://github.com/pallavibehurageek-cyber/Hessian-Guided-BFP2-Quantization-Accelerator)
- [8×8 Weight-Stationary Systolic Array](https://github.com/pallavibehurageek-cyber/8x8-Weight-Stationary-Systolic-Array)

