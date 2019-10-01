Welcome to the opae-xilinx wiki!

## OPAE was released by Intel in 2017. 
_The Open Programmable Acceleration Engine (OPAE) Technology, included as part of the common developer interface between the Intel Xeon processor and an accelerator, is open code that improves developer productivity with a lightweight, consistent API across FPGA accelerator generations and platforms. Intel made this capability open to support a strong developer ecosystem for Intel Xeon processors with FPGA acceleration. **The hardware-specific FPGA resource details are abstracted from the application developer, letting them focus on accelerating their workload instead of figuring out how to communicate with the FPGA.** As part of this announcement, Intel has released OPAE on [GitHub](https://github.com/OPAE). **Open sourcing the technology will help foster an open ecosystem and encourage the use of FPGA acceleration in the data center.**_

## Since then, there have been [requests for porting OPAE to Xilinx FPGA devices](https://forums.xilinx.com/t5/SDAccel/OPAE-Port-to-Xilinx-FPGA-Devices/td-p/840596).
While studying the OPAE SDK, I realized that it is not only possible to port OPAE to Xilinx FPGA devices, but also important to make OPAE a cross vendor platform which can abstract away the vendor specific features of FPGA devices. Both targeting the Data Center market and facilitating the adoption of FPGA devices, Intel and Xilinx provide equivalent technologies and drivers. Traditionally, those technologies and drivers form a barrier, preventing applications and accelerators from migrating freely among FPGA device vendors. However, based on what has been [well documented by OPAE](https://opae.github.io/), a further unified SW API and a more commonly used HW interface provide FPGA accelerator SW/HW developers with an opportunity to write programs that can be deployed across FPGA devices and vendors. 

## The "opae-xilinx" project is an attempt to make [OPAE vendor neutral](https://github.com/RSPwFPGAs/opae-xilinx/wiki/The-evolution-to-Vendor-Neutral-OPAE).
The project will be carried on along the following steps:
1. Emulate the FIU and AFU interface with a Xilinx FPGA PCIe development board.
2. Emulate the FME interface by modifying the OPAE-SDK to use Xilinx drivers.
3. Modify the OPAE-SDK for a set of vendor-neutral SW APIs and HW interfaces.