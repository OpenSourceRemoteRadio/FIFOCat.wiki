# Welcome to the FIFOCat wiki!
# Update in progress
# Overview

In a large FIFO based architecture, timing violations can be mostly seen on the read and write enable signals of the FIFO. By replacing the major FIFO (Larger in size) with more number of cascaded FIFOs (Smaller in size), the number of violations can be reduced where the memory can be synchronous or asynchronous. A simple example of splitting 64K depth FIFO into multiple Cascaded FIFOs of 4K depth is shown below.

![Cascaded FIFO](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/fifo_cascade.jpg)

## Requirement

Following are the key requirements for CAT FIFO.

![Requirements](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/requirements.jpg)

## Resource Analysis
The resource and memory violation analysis of Cascaded FIFO against Single FIFO over different projects targeted on the A10 device “10AS066N3F40E2SGE2” can be shown below.

![Resource Analysis](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/resources.jpg)

The Key points are,
* Major reduction in the number of Memory Violations & Total Violations
* Linear increment in the FMax
* Total memory block count is same for both single to Cascaded FIFO

## Violation Chart

![Violation Chart](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/violation_chart.jpg)

## FMax Chart

![FMax Chart](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/fmax_chart.jpg)

## RTL generation using Automated Tool

###Tool Description

The tool uses bat and tcl scripts to invoke Quartus_sh and generate RTL for the Cascaded FIFO. It uses QUARTUS_ROOTDIR user environment variable to find the Quartus installation path.

#### Limitations

* Supports only synchronous FIFO

#### Folder Details

* The “scripts” folder contains the tcl script to create the wrappers for CAT-FIFO. It gets the input parameters required for FIFO creation from the params_in.txt file.
* Some of the parameters like FIFO depth, bit width and CAT-FIFO depth can be specified by the user while executing the tool.
* The parameters in the “params_in.txt” file is modified according to the values specified by the user while running the tool and written in to the “params.txt” in the out folder.
* The generated output files like the FIFO IP and wrappers can be stored in the “out” folder.
* cat_fifo_xk_to_yk_wrap.v and single_cat_fifo_wrap.v are the RTL wrappers generated in the out folder.
* Note that the FIFO IP module should be generated using the input parameters as that specified in the “params.txt” by the user

![Folder Structure](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/folder_structure.jpg)

### Tool Execution

Following are the Key points to setup and run the CAT-FIFO tool. tclsh.exe is used to run the CAT-FIFO tool.
1.	Open **tclsh** Prompt and change to the directory /scripts.
2.	Execute the following command **source run.tcl**

![Execution step1](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/source_tcl.jpg)

3.	Choose the device from the list by entering the values from 1 to 13. Note: This tool is tested only with the Arria 10 device. So choose the value 7 for selecting “Arria 10”.

![Execution step2](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/device_sel.jpg)

4.	Choose the valid FIFO depth you want to create from the list 1 to 16.

![Execution step3](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/fifo_depth_sel.jpg)

5.	Select the valid bit width of the fifo. The bit width should be divisible by 4 and the minimum and maximum bit widths of the FIFO are 4 and 256 respectively.

![Execution step4](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/bitwidth_sel.jpg)

6.	Specify the depth of the Cascaded FIFO. So that, it will split the larger size FIFO into multiple smaller Cascaded FIFOs. The size of Cascaded FIFO should not be less than 4 words and greater than the larger FIFO size. In this case, 32K size of FIFO is split into 32 Cascaded FIFOs of size 1k. And also the FIFO size should be divisible by Cascaded FIFO’s size.

![Execution step5](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/fifo_depth_msg.jpg)

7.	Once generated, it will list the required output files along with its relative paths.

![Generation](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/generation.jpg)

## System Integration

![System Integration](https://github.com/OpenSourceRemoteRadio/FIFOCat/blob/master/doc/images/system_integration.jpg)

In the implementation, HPS injects data to the 64K pattern buffer and the output of the same is read back and verified. Instead of implementing the pattern buffer as a single 64K FIFO, efficiency can be improved to a higher level by implementing the same pattern buffer as a cascaded chain of 4K depth FIFOs. Cat_Fifo tool can be used to generate the cascaded fifo architecture.