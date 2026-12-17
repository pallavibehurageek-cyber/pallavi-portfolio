# Pallavi Behura — Digital Hardware Portfolio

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

### 8×8 Weight-Stationary Systolic Array
A 64-processing-element SystemVerilog accelerator using weight-stationary dataflow. The repository documents directed self-checking tests (80/80 reported) and process-specific physical-design experiments on SkyWater 130 nm and ASAP7 7 nm, plus an IHP SG13G2 flow. The Caravel tapeout-track precheck is 8/13; tapeout approval, completed sign-off and fabrication are not claimed.

### Continuous-Flow 4096-Point FFT / IFFT Accelerator
A ROM-free, conflict-free radix-16³ architecture exploring occupancy-driven clock gating, CORDIC optimization and memory word-length choices. The repository documents 15/15 functional tests, a 19.08% area reduction and a 54.7% power-estimate reduction at 100% occupancy against a reproduced baseline. Power values are pre-clock-tree estimates in the documented 45 nm flow.

### RISC-V SoC with Custom ML Accelerator
PicoRV32 RV32IM processor, AXI4-Lite-to-APB bridge, 8 KB BRAM, Q4.4 fixed-point 4×4 matrix accelerator, APB UART and bare-metal firmware. Repository-reported FPGA timing includes 158 MHz Fmax and +3.67 ns WNS.

### AXI4-Lite PWM Peripheral
[Repository](https://github.com/pallavibehurageek-cyber/AXI4-Lite-PWM-Peripheral-RTL-UVM-Verification)  
Synthesizable Verilog peripheral with independent AW/W/B/AR/R control paths, WSTRB-aware memory-mapped registers, fixed-duty and breathing modes, sticky overflow W1C status and PWM interrupt output. The repository includes an RTL testbench and a separate UVM environment with driver, monitor, scoreboard, coverage, sequences, RAL and SVA sources. The UVM/SVA environment has not yet been compiled or run in a compatible simulator; source-level protocol behaviours requiring review are documented.

### APB RAM — SystemVerilog RTL & Verification
[Repository](https://github.com/pallavibehurageek-cyber/APB-RAM-RTL-UVM-Verification)  
32-word × 32-bit APB RAM with configurable wait-state behaviour. Verification sources include stimulus/sequences, driver, monitor, scoreboard, assertions and functional coverage. An Icarus Verilog smoke-test workflow is included, but it is not evidence of a full UVM/SVA regression or sign-off.

### EvoFFT — Stage-Wise Mixed-Precision FFT
Python-driven NSGA-II exploration of stage-wise FP4/FP8 FFT configurations and trade-offs among numerical quality, LUT area, power and latency.

## Active hardware experiments

- **MaskCore CNN Accelerator:** in-progress exploration of arithmetic masking across weights, activations and partial sums. No physical side-channel resistance, security certification or tapeout is claimed.
- **Hessian-Guided BFP2 Accelerator:** in-progress study of Hessian-guided grouping and a 2-bit block-floating-point channel-scatter datapath. Full reference equivalence and hardware validation remain in progress.

## Experience

The live portfolio lists two DRDL project-internship engagements. The documented work titles and dates are shown on the website; no additional project scope is implied here.

## Technical toolkit

| Category | Tools and concepts |
|---|---|
| HDL and RTL | Verilog, SystemVerilog, VHDL, FSMs, datapaths, memory-mapped registers, fixed-point arithmetic |
| Protocols and architecture | AMBA AXI4-Lite, AMBA APB, RISC-V, MIPS32, UART, arbitration and SoC integration |
| Verification | SystemVerilog testbenches, UVM-oriented components, transactions, drivers, monitors, scoreboards, SVA, functional coverage and waveform debug |
| Simulation and FPGA | Xilinx Vivado, Icarus Verilog, GTKWave, Riviera-PRO, Quartus Prime |
| Synthesis and PPA | Cadence Genus, Yosys, OpenROAD, OpenSTA, OpenRAM, timing, area, PPA and SAIF-based power analysis |
| Programming | Python, C, C++, RISC-V Assembly, MATLAB, GNU Octave, Tcl and Bash |
| AI/ML and scientific computing | PyTorch, Torchvision, NumPy, pandas, SciPy, Matplotlib and Jupyter; FFT/IFFT, CORDIC, fixed-point, FP4/FP8 and BFP2 workflows |
| Hardware security | Arithmetic masking, TVLA, ADLA, second-order analysis, SDF/glitch-aware evaluation and QIF experiments (with project-specific limitations) |
| Embedded, RF and lab | ESP32, Arduino IDE, ANSYS HFSS, Altair FEKO, DSO, logic analyzer, spectrum analyzer and VNA; OpenCV and MediaPipe |

## Project accuracy notes

- 8×8 array metrics are process-specific block-level results; the Caravel tapeout-track precheck is 8/13, and the ASAP7 PDN analysis records an unresolved worst-case IR-drop issue. No tapeout approval or fabrication is claimed.
- FFT/IFFT metrics are repository-reported comparisons against a reproduced baseline under the documented 45 nm flow. Power estimates are pre-clock-tree.
- SoC timing values are taken from the documented FPGA implementation flow.
- APB RAM functional debug and scoreboard refinement remain ongoing.
- BFP2 full reference equivalence and timing closure remain in progress.
- MaskCore is work in progress. No physical side-channel resistance, security certification or tapeout result is claimed.
- 128-point FFT RTL is available; simulation and numerical verification remain pending.

## Implementation

Built with semantic HTML, responsive CSS and vanilla JavaScript. The site includes responsive navigation, category-based project filters, expandable project notes, coloured tool badges, and an engineering-themed purple/cyan/coral visual system. It is deployed through GitHub Pages.

To preview locally, clone the repository and open `index.html` in a browser.
