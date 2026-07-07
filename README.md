Typing SVG
whoami()
python

class HardwareEngineer:
    location = "India"
    current_work = "Building high-speed vision accelerators for defense/aerospace applications"
    focus = [
        "FPGA Architecture & Verilog HDL",
        "Edge AI & Real-time Image Processing",
        "System-on-Chip (SoC) Integration (ARM Cortex-M + FPGA)",
        "Hardware-Software Co-design (APB3/AXI/AHB)"
    ]
    def build(self):
        return "Systems that execute with zero latency and maximum reliability."
⚡ Recent Milestones
Custom Hardware	Optimization	Integration
Built a real-time Color Centroid Tracker	Eliminated frame-buffers via streaming architecture	Bridged hardware and software via APB3 memory-maps
⚙️ Tech Stack & Toolkit
🛠️ Hardware & Languages
HDL: Verilog, SystemVerilog, VHDL
Firmware: C, C++, Assembly
Scripting: Python, Bash, TCL
Protocols: APB3, AXI, I2C, UART, SPI
🔬 Software & Environments
EDA Tools: Microchip Libero SoC, ModelSim, Vivado
Workflows: SmartDesign, BFM Simulation, Timing Closure
Version Control: Git, GitHub
Systems: Linux, Windows
🚀 Featured Project: Multi-Color Dot Detector
What it is: A custom Edge-AI vision accelerator built from scratch for a SmartFusion2 FPGA.

Highlights:

Ingests a live 24MHz camera feed (OV7670) and processes pixels completely "on-the-fly" without utilizing any block RAM for frame buffering.
Dynamically calculates the center of mass (centroid) of colored objects across an 8-cell spatial grid.
Features Clock Domain Crossing (CDC) synchronization, advanced overflow protection, and a custom APB3 slave interface.
Includes an automated ModelSim Testbench with a Bus Functional Model (BFM) script to simulate ARM processor interactions.
