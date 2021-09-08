# Getting started:-
After the repo has been cloned,
*  `cd ELM_BringUP_PSDDR`
* Verify the branch by doing- `git branch`. This option should say you are in the main branch.

## Requirements
  - Vivado Design Suite (V2020.1) + Vitis installed
  - Board connected to the system with JTAG and USB-UART connection

## Hardware (HW) configuration in Vivado-
There are 2 options available here-

* Create project from the scratch- Use the Tcl file to configure ZYNQ in Vivado and export XSA in Vitis and test DDR.
* Use existing Vivado project- Ready to test version 

### Creating Project from scratch:-

#### PS-DDR interface in vivado
The HW configuration is done using Vivado Design Automation and IP integrator for simplicity. To automate the process of HW configuration, a Tcl script is developed.

### Launching Vivado
#### Steps to launch Vivado on madorsky-d2
-	run this script, shown relative to the home directory:

```
> mkdir yourProjName # make a directory to create a vivado project, provide directory name as per your choice.
> ~/bin/viv201.sh  
```



#### Running the TCL script-
1. After launching the Vivado, There are 2 options available to run the Tcl script
1.1 Using the Tcl console - Highlighted in Red below

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/Viv201Window1.png)

> Run the following commands:-
(make sure you are in the ELM_BringUP_PSDDR directory)

```> cd ELM_BringUP_PSDDR/tcl ``` \
```> source psddr.tcl      ```
 
1.2. In Vivado GUI, Use option Tools-> Run Tcl Script
Here, the Tcl file is sourced by using GUI instead of using the command line.
![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/Viv201Window2.png)

Both approaches do the same job.

Incase you wish to launch via terminal use- `vivado -source ./tcl/psddr.tcl`

The TCL script does the following tasks-
-	Checks if the script is running the correct version (2020.1 or 2019.1).
-	Creates the new Vivado project at the current working directory (where the Tcl is sourced) with the device as- xczu4cg-sfvc784-1-e
-	Creates the block design in IP integrator with name ‘ps_block’
-	Configures ZYNQ UL+ IP with required parameters
       -	DDR
       -	Clocks
       -	PSU banks(0-3) IO standards
       -	UART (MIO 5...9)
-	Validates and saves the design
-	Generate the HDL wrapper in the target language and add it to the source file as a top module.
-	Generates the Output products
-	Export the XSA file (without bit file)
	 

## Vitis 

1.  After XSA is exported, go to `Tools-> Launch Vitis IDE`. Select the project workspace in your local project directory. Once the Vitis IED is launched, select `Create Application Project->Create a new platform from hardware (XSA)` and browse the XSA file from the local project directory and click `next`.

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/PlatformProj.jpg)


2. In the next window, (New Application Project) specify the application project name and select the target processor for the application project, for example, `psu_cortex53_0` and click `next`

3. The next window `Domain`, verify the settings as-

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/domain.jpg) 


4.The next window would show the example templates available from Xilinx. The application template used for this testing is  ‘**ZYNQ DRAM tests**’. Click Finish.

5. Select the application in the `Explorer` window and right click and `Build project`. Wait till the project builds. Now, select the application in the `Explorer` window, locate the green button `Run` tab, and select `Run Configuration`.

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/runConfig1.jpg)

6. In the Run configuration window, double click, Single Application Debug (GDB), and follow the settings in the `Target Setup` window. and Click `Apply` and then `close`.

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/runConfig2Updated.jpg)
       
7. Before hitting ‘Run’, make sure the JTAG and USB-UART connection is done on the board and the board is powered ON.
8. Verify the USB port by command- `dmesg | grep ttyUSB`. 
9. Open up a terminal/xterm and do- `screen /dev/ttyUSBx 115200`.
10. Now, hit the `Run` button. A pop-up window named `Run-As` would appear, select Launch on Hardware (Single Application Debug(GDB)).
11. If the run is successful, the below window would appear on the serial console.

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/10.jpg)

11. The DDR test application is an interactive test, where the user can test the DDR for various memory ranges by selecting the appropriate command shown above.
12. The total range to which we can test is 4GB. So press `‘8’` and hit <Enter>, it will start testing the selected range (4GB) with 15 different data patterns, starting from the logical address ‘0x0000000000000000’.

![](https://github.com/bkushal26/ELM_BringUP_PSDDR/blob/main/wiki_images/11.jpg)

13. In the ‘src’ tab, a document named ‘ZYNQMP_DRAM_DIAGNOSTICS_TEST.doc’ would be available, which briefs about the test patterns being used.

## Use existing project from the git repo-

***
1. Launch Vivado project in `myProj` directory. and then launch Vitis. 
```
> cd ELM_BringUP_PSDDR/myProj
> vivado project_1.xpr &  #launch Vivado 2020.1
> tools->Launch Vitis IDE
```
2. Once the Vitis is launch, select the workspace as the directory to which the repository is cloned.
` directory/to/repo/cloned/ELM_BringUP_PSDDR`
3. Then verify the Run configurations.
4. Connect to the serial port. 
5. `Run` the Application (psDDR).

