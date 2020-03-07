A full-system simulation, which involves application/driver software code and FIM/AFU hardware logic, not only speeds up the development and debugging process of the SW/HW interface, but also enables the evaluation of this full-stack solution without a physical FPGA acceleration card.

Log 12182019

Screen capture of successful OPAE driver scan results and dmesg:
![](https://github.com/RSPwFPGAs/opae-xilinx/blob/master/doc/pics/opae_scan_cmd_list.png)

Screen capture of OPAE driver behaviour on feature RAM in FIM:
![](https://github.com/RSPwFPGAs/opae-xilinx/blob/master/doc/pics/opae_scan_sim_wave.png)


Log 03072020

First accelerator App utilizing DMA over PCIe runs successfully!