Welcome to the ELM_BringUP_PSDDR wiki!

## Intro
ELM stands for Embedded Linux Mezzanine, which is a small device based on Ultrascale+ ZYNQ FPGA. The main purpose of ELM is to serve as an onboard control interface for ATCA modules. These test suites are being developed to automate/semi-automate the bring-up tests of the ELM.
This manual includes the ZYNQ-DDR interface testing steps from HW configuration to SDK project building and actual testing on ELM. The DDR tests have to be done by a software program that already exists. The testing software should write various data patterns into the memory and then read back, thus we can check if the signal conditions of the PS-DDR interface are good enough or not. The DDR4 memory on the board is MT40A1G16KNR-075:E is the main RAM for the CPU having a total range of 4GB.

## Tests using Vivado2020.1 and Vitis 
The test instructions for Vivado2020.1 and Vitis can be found here [here](https://github.com/bkushal26/ELM_BringUP_PSDDR/wiki/Test-instructions-for-Vivado2020.1-and-Vitis)

## Tests using Vivado2019.1 and SDK 
The test instructions for Vivado2019.1 and SDK can be found [here](https://github.com/bkushal26/ELM_BringUP_PSDDR/wiki/Test-instructions-for-Vivado2019.1-and-SDK)

**_Note- Wiki is under update_**
