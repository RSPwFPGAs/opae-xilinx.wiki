Welcome to the opae-xilinx wiki!

## OPAE was released by Intel in 2017. 
_The Open Programmable Acceleration Engine (OPAE) Technology, included as part of the common developer interface between the Intel Xeon processor and an accelerator, is open code that improves developer productivity with a lightweight, consistent API across FPGA accelerator generations and platforms. Intel made this capability open to support a strong developer ecosystem for Intel Xeon processors with FPGA acceleration. **The hardware-specific FPGA resource details are abstracted from the application developer, letting them focus on accelerating their workload instead of figuring out how to communicate with the FPGA.** As part of this announcement, Intel has released OPAE on [GitHub](https://github.com/OPAE). **Open sourcing the technology will help foster an open ecosystem and encourage the use of FPGA acceleration in the data center.**_

## Since then, there has been [requests for porting OPAE to Xilinx FPGA devices](https://forums.xilinx.com/t5/SDAccel/OPAE-Port-to-Xilinx-FPGA-Devices/td-p/840596).
While studying the OPAE SDK, I realized that it is not only possible to port OPAE to Xilinx FPGA devices, but also important to make OPAE a cross vendor platform by abstracting the vendor specific features of FPGA devices, providing a unified API to acceleration SW developers.
