# Lab/Tutorial 4

In this tutorial, some contexts use Synopsys tutorials from Hamid Nahmoodi (SFSU) and John Sanguinetti (verilog dot com). All the tools and EDK are given thru Synopsys University Program. Some lab examples are referred from [MIT 6.375](http://csg.csail.mit.edu/6.375/6_375_2016_www/index.html) and [UCSD CSE141L](https://cseweb.ucsd.edu/classes/wi08/cse141L/Slides/verilog_deux.pdf).

## Introduction

In this tutorial, you will learn how to do RTL (register transfer level) design to build your circuit with HDL (hardware description language) for EDA (electronic design automation)

You will synthesize two sets of HDL, which are 4-bit binary full adder (week1) and greatest common devisor (gcd) (week2-3).


In this lab4, we introduce Synopsys RTL design toolkit, which are VCS, Design Compiler, Fusion Compiler, VCS RTL Verification solution.

In this lab, you need to review at least 2 hours for the following website to review your Verilog programming skill, debugging method, and design examples. After 2 hours review, you need to follow RTL design step to make the final layout with design automation process.

## Lab4 Schedule

Lab4 is 2-week lab and here are the details for given lab

- Lab4-week1: Verilog Review, 4-bit full adder Chip.

- Lab4-week2: Synthesis of the given GCD design.


## Lab4-Week1: Part 1. HDL (Hardware Description Language)- Verilog Language

We will use Verilog, which is standardized as IEEE 1364, a hardware description language (HDL) used to model electronic systems. It is most commonly used in the design and verification of digital circuits at the register-transfer level (RTL) of abstraction. ([refer Wikipedia](https://en.wikipedia.org/wiki/Verilog))

Here is Verilog tutorials consist of 5 Chapters as follows:

| Chapter  | Title | Detail |
| -------- | ------ | ------- |
| 1 | Introduction, Hierarchy, and Modeling Structures. | This section provides background about the history of Verilog. It also introduces some of the basic structures of Verilog models. |
| 2 | Syntax, Lexical Conventions, Data Types, and Memories | This section addresses the syntax and semantics of the core features of the language. |
| 3 | Expressions and Simulation Mechanics | This section covers the components of Verilog expressions and the order of execution in Verilog models. |
| 4 | Gate Level Modeling | This section covers gate level modeling constructs. It covers the semantics of Verilog primitives, port expressions, delays, strengths, and user-defined primitives. |
| 5 | Behavioral and Register Transfer Level Modeling | This section covers the remainder of the language basics: assignments of all kinds, control constructs, time and event controls, tasks and functions, and examples. |

You need to review from chapter 1 thru Chapter 5, Chapter 6-9 can be references for your Verilog programming.


Go to the following Verilog tutorial

__[Click here for Verilog Tutorial](http://www.asic-world.com/verilog/index.html)__

You should finish this tutorial first for 2 hours at least.


## Lab4-Week1: Part 2. Synopsys Verilog Compiler Simulator (Verilog Compiler) Tutorial
For the Verilog editor, `vi` or `emacs` is recommended, but you are free to use `vim` as well.

Synopsys Verilog Compiler Simulator is a tool from Synopsys specifically designed to simulate and debug designs. This tutorial basically describes how to use VCS, simulate a verilog description of a design and learn to debug the design. VCS also uses VirSim, which is a graphical user interface to VCS used for debugging and viewing the waveforms.

There are three main steps in debugging the design, which are as follows
1. Compiling the Verilog/VHDL source code.
1. Running the Simulation.
1. Viewing and debugging the generated waveforms.

You can interactively do the above steps using the VCS tool. VCS first compiles the
verilog source code into object files, which are nothing but C source files. VCS can
compile the source code into the object files without generating assembly language files.
VCS then invokes a C compiler to create an executable file. We use this executable file to
simulate the design. You can use the command line to execute the binary file which
creates the waveform file

In this tutorial, we would be using a simple counter example . Find the verilog code and
testbench at the end of the tutorial.

- RTL Source code:

[counter.v](https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/counter.v)

- Testbench of RTL:

[counter_tb.v](https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/counter_tb.v)

From server, you can create your RTL folder and download

Under your eecs168 folder,

```
mkdir lab4-rtl
cd lab4-rtl
mkdir counter
cd counter
```

and download two files

```
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/counter.v
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/counter_tb.v
```

1. In the “counter” directory, compile the verilog source code by typing the following at the
machine prompt.
```
vcs counter_tb.v counter.v
```

You can see the following successful compilation message

```
Warning-[LNX_OS_VERUN] Unsupported Linux version
  Linux version 'CentOS release 6.7 (Final)' is not supported on 'x86_64'
  officially, assuming linux compatibility by default. Set VCS_ARCH_OVERRIDE
  to linux or suse32 to override.
  Please refer to release notes for information on supported platforms.

                         Chronologic VCS (TM)
         Version K-2015.09-SP1-1 -- Mon Feb 22 13:43:12 2016
               Copyright (c) 1991-2015 by Synopsys Inc.
                         ALL RIGHTS RESERVED

This program is proprietary and confidential information of Synopsys Inc.
and may be used and disclosed only as authorized in a license agreement
controlling such use and disclosure.

Parsing design file 'counter_tb.v'
Parsing design file 'counter.v'
Top Level Modules:
       timeunit
       counter_testbench
TimeScale is 1 ns / 10 ps
Starting vcs inline pass...
2 modules and 0 UDP read.
recompiling module timeunit
recompiling module counter_testbench
Both modules done.
make: Warning: File `filelist.cu' has modification time 0.17 s in the future
make[1]: Warning: File `filelist.cu' has modification time 0.16 s in the future
rm -f _csrc*.so linux_scvhdl_*.so pre_vcsobj_*.so share_vcsobj_*.so
make[1]: warning:  Clock skew detected.  Your build may be incomplete.
make[1]: Warning: File `filelist.cu' has modification time 0.15 s in the future
make[1]: warning:  Clock skew detected.  Your build may be incomplete.
if [ -x ../simv ]; then chmod -x ../simv; fi
g++  -o ../simv   -Wl,-rpath-link=./ -Wl,-rpath='$ORIGIN'/simv.daidir/ -Wl,-rpath=./simv.daidir/ -Wl,-rpath='$ORIGIN'/simv.daidir//scsim.db.dir  -m32 -m32 -rdynamic   amcQwB.o objs/amcQw_d.o   _22827_archive_1.so  SIM_l.o       rmapats_mop.o rmapats.o rmar.o  rmar_llvm_0_1.o rmar_llvm_0_0.o          /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libzerosoft_rt_stubs.so /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libvirsim.so /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/liberrorinf.so /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libsnpsmalloc.so    /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libvcsnew.so /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libsimprofile.so /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libuclinative.so   -Wl,-whole-archive /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/libvcsucli.so -Wl,-no-whole-archive          /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/vcs_save_restore_new.o /usr/local/synopsys/K-2015.09-SP1-1/linux/lib/ctype-stubs_32.a -ldl  -lc -lm -lpthread -ldl
../simv up to date
make: warning:  Clock skew detected.  Your build may be incomplete.
CPU time: .132 seconds to compile + .249 seconds to elab + .230 seconds to link
```


By default the output of compilation would be a executable binary file is named `simv`.
You can specify a different name with the -o compile-time option. VCS compiles the
source code on a module by module basis. You can incrementally compile your design
with VCS, since VCS compiles only the modules which have changed since the last
compilation.

Now, execute the simv command line with no arguments. You should see the output
from both vcs and simulation and should produce a waveform file called counter.dump in
your working directory.

```
./simv
```

Simulation result will be shown as below

```
Chronologic VCS simulator copyright 1991-2015
Contains Synopsys proprietary information.
Compiler version K-2015.09-SP1-1; Runtime version K-2015.09-SP1-1;  Feb 22 13:45 2016
time=    0 ns, clk=0, reset=0, out=xxxx
time=   10 ns, clk=1, reset=0, out=xxxx
time=   11 ns, clk=1, reset=1, out=xxxx
time=   20 ns, clk=0, reset=1, out=xxxx
time=   30 ns, clk=1, reset=1, out=xxxx
time=   31 ns, clk=1, reset=0, out=0000
time=   40 ns, clk=0, reset=0, out=0000
time=   50 ns, clk=1, reset=0, out=0000
time=   51 ns, clk=1, reset=0, out=0001
time=   60 ns, clk=0, reset=0, out=0001
time=   70 ns, clk=1, reset=0, out=0001
time=   71 ns, clk=1, reset=0, out=0010
time=   80 ns, clk=0, reset=0, out=0010
time=   90 ns, clk=1, reset=0, out=0010
time=   91 ns, clk=1, reset=0, out=0011
time=  100 ns, clk=0, reset=0, out=0011
time=  110 ns, clk=1, reset=0, out=0011
time=  111 ns, clk=1, reset=0, out=0100
time=  120 ns, clk=0, reset=0, out=0100
time=  130 ns, clk=1, reset=0, out=0100
time=  131 ns, clk=1, reset=0, out=0101
time=  140 ns, clk=0, reset=0, out=0101
time=  150 ns, clk=1, reset=0, out=0101
time=  151 ns, clk=1, reset=0, out=0110
time=  160 ns, clk=0, reset=0, out=0110
time=  170 ns, clk=1, reset=0, out=0110
All tests completed sucessfully


$finish called from file "counter_tb.v", line 55.
$finish at simulation time  171.0 ns
           V C S   S i m u l a t i o n   R e p o r t
Time: 171000 ps
CPU Time:      0.350 seconds;       Data structure size:   0.0Mb
Mon Feb 22 13:45:00 2016
```


## Lab4-Week1: Part 3. Design Compiler for Synthesis

In this tutorial you will gain experience using Synopsys Design Compiler (DC) to perform hardware synthesis. A synthesis tool takes an RTL hardware description and a standard cell library as input and produces a gatelevel netlist as output. The resulting gate-level netlist is a completely structural description with standard cells only at the leaves of the design.

Internally, a synthesis tool performs many steps including high-level RTL optimizations, RTL to unoptimized boolean logic, technology independent optimizations, and finally technology mapping to the available standard cells. Good RTL designers will familiarize themselves with the target standard cell library so that they can develop an intuition on how their RTL will be synthesized into gates.

In this tutorial you will use Synopsys Design Compiler to elaborate the RTL for our example 4-bit full adder circuit, set optimization constraints, synthesize the design to gates, and prepare various area and timing reports. You will also learn how to read the various DC text reports and how to use the graphical Synopsys Design Vision tool to visualize the synthesized design.

First, go to `lab4-rtl` folder and make workspace folder for `4-bit full adder`

open 'vi', 'emacs', or 'vim' to edit this file

```
vi fa_4bit.v
```

`fa_4bit.v` file should contain the following code

```
module fa_4bit( cin, cout, ain, bin, sum );

	input cin;
	input [3:0] ain, bin;
	output [3:0] sum;
	output cout;

	assign {cout,sum} = ain + bin + cin;

endmodule // fa_4bit
```

Please follow these steps to edit this file:
1) Type `i` to switch into 'insert' mode so that you can start editing the file.
2) Type-in or copy-paste the above code into your file.
3) Once you're done, press the escape key Esc to get out of 'insert' mode and back to 'command' mode.
4) Type `:wq` to save and exit your file.

Once Verilog file is ready, we need to do SYNTHESIS, which is a transformation process from RTL to gate-level design (another synthesized Verilog). Type the following command to launch Design Compiler.

```
dc_shell-xg-t
```

- launch dc_shell (dc_shell-xg-t) for design compiler.

![fig1](images/fig1.png)

_**Fig. 1. Launch Design Compiler**_

- launch gui_start for design vision, which is GUI interface for design compiler
![fig2](images/fig2.png)

_**Fig. 2. Launch Design Vision for GUI Version of Design Compiler**_

First we need to choose Synopsys 90nm model for design process.

- File-> Setup and choose model for your library
![fig3](images/fig3.png)

_**Fig. 3. Choose Setup for library setup.**_

**Replace** the default your_library with the following files

__You can search for the keywords 'link', 'target' and 'symbol' in the window that pops up, and attach the following libraries.__

- Link library
```
/usr/local/synopsys/pdk/SAED90nm_EDK_10072017/SAED90_EDK/SAED_EDK90nm_REF/references/ChipTop/ref/saed90nm_fr/LM/saed90nm_typ.db
```
- Target Library
```
/usr/local/synopsys/pdk/SAED90nm_EDK_10072017/SAED90_EDK/SAED_EDK90nm_REF/references/ChipTop/ref/saed90nm_fr/LM/saed90nm_typ.db
```
- Symbol Library
```
/usr/local/synopsys/pdk/SAED90nm_EDK_10072017/SAED90_EDK/SAED_EDK90nm_REF/references/ChipTop/ref/icons/saed90nm.sdb
```

![fig4](images/fig4.png)

_**Fig. 4. Application setup window**_

Now, we need to set logic VDD and VSS net wire name.

in the dc_shell command shell at the bottom, the following inputs should be typed.

```
set mw_logic1_net "VDD"
```
![fig5](images/fig5.png)

_**Fig. 5. VDD Setup**_

```
set mw_logic0_net "VSS"
```
![fig6](images/fig6.png)

_**Fig. 6. VSS Setup**_


Use your 4-bit full adder you already typed.

You already made new Verilog file, (fa_4bit.v)


Syntax error checking for your Verilog file.

```
analyze -format verilog "fa_4bit.v"
```

Elaborate your design module, during elaboration DC will report all state inferences. This is a good way to verify that latches and flip-flops are not being accidentally inferred.

```
elaborate fa_4bit -architecture verilog -library DEFAULT
```

Link your design module

```
link
```

The check_design command checks that the design is consistent. You will not be able to synthesize your design until you eliminate all ERRORS. Many WARNINGS are not an issue, but it is still useful to skim through this output.

```
check_design
```

Compile your design module, The `compile` command begins the actual synthesis process that transforms your design into a gate-level netlist.

```
compile
```

After your compilation done, you need to create schematic of the synthesized RTL code.

Once you click the symbol (fa_4bit), you can see how it was compiled/synthesized as shown in fig50. 
![fig50](images/fig50.png)

_**Fig. 50. Synthesized schematic**_

We finished the synthesis, so we save the synthesized design.

```
write -format ddc -output "fa_4bit_synthesized.ddc"
```

We also need to create gate-level verilog synthesized file.

```
write -format verilog -output "fa_4bit_synthesized.v"
```

You can check this file to see what Design Compiler has done for us.

Furthermore, we need to write a design constraint file.

```
write_sdc -nosplit "fa_4bit_const.sdc"
```

Now you can exit Design Compiler

```
exit
```

The layout of the adder is made with Fusion Compiler in [Part 4](#lab4-week1-part-4-fusion-compiler-fc-from-rtl-to-layout).

## Lab4-Week1: Part 4. Fusion Compiler (FC) from RTL to Layout

In this part you use Synopsys Fusion Compiler (FC) to turn the 4-bit full adder (`fa_4bit`) into a finished layout. FC replaces IC Compiler in this lab. In week 2 you will run the same flow for GCD. FC also does synthesis, so it starts again from the RTL: it does not use your DC netlist from Part 3. It uses the SAED 32 nm libraries.

This section has only what you need to do. Each step has a **Details** link to an explanation of its inputs, what it does, its outputs and what to look at. The explanations are in the [appendix](#appendix-fusion-compiler-flow-in-detail-optional) at the end of this page. Reading them is optional.

### 4.1 Setup

**1. Download and unpack the package (once).** Download [lab4_fc.tgz](lab4_fc.tgz) into your `lab4-rtl` folder and unpack it:

```
cd ~/eecs168/lab4-rtl
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/lab4_fc.tgz
tar -xzf lab4_fc.tgz
cd lab4_fc
```

**2. Set `FC_HOME` (once).** `FC_HOME` in `env.sh` tells the shell where Fusion Compiler is installed. First check whether it is already set:

```
source env.sh
```

If this prints `found  fc_shell -> ...`, go on to step 3. If it prints `MISSING fc_shell`:

1. Find Fusion Compiler. Every Synopsys tool on Bender is installed in `/usr/local/synopsys/<tool>/<version>/`:

   ```
   ls /usr/local/synopsys/*/*/bin/fc_shell
   ```

   If this prints more than one line, use the newest version (`W-2024.09` is newer than `V-2023.12`). If it prints `No such file or directory`, search a wider area with `find /usr/local /opt -path '*/bin/fc_shell' 2>/dev/null` and use the path it prints.

2. Open `env.sh` with `vi env.sh`. Set `FC_HOME` to the printed path **without** `/bin/fc_shell` at the end. For example, if `ls` printed `/usr/local/synopsys/fusioncompiler/W-2024.09-SP5/bin/fc_shell`, the line becomes:

   ```
   FC_HOME="/usr/local/synopsys/fusioncompiler/W-2024.09-SP5"
   ```

   This is only an example. Use the path that your `ls` printed.

3. Run `source env.sh` again. It should now print `found  fc_shell -> ...`. If it does not, check the path in `env.sh` for typos.

**3. In every new terminal**, run this before you use `make`:

```
cd ~/eecs168/lab4-rtl/lab4_fc
source env.sh
```

To see the layout you need a graphical session (VNC or `ssh -X`), the same as for Design Vision.

### 4.2 Run the flow

The flow has 8 steps. Run them **one at a time, in this order**. Wait until a step has finished before you start the next one.

```
make DESIGN=fa_4bit elaborate
make DESIGN=fa_4bit synthesis
make DESIGN=fa_4bit floorplan
make DESIGN=fa_4bit place
make DESIGN=fa_4bit cts
make DESIGN=fa_4bit route
make DESIGN=fa_4bit finish
make DESIGN=fa_4bit outputs
```

Always include `DESIGN=...`. Each step is a new FC session, and this is how it knows which design to work on. In week 2 you will use `DESIGN=gcd`.

| # | Step | What it does | Details |
| --- | --- | --- | --- |
| 1 | `elaborate` | Reads the RTL. | [Step 1](#fc-step-1-elaborate) |
| 2 | `synthesis` | Synthesizes the RTL into SAED32 gates and writes the synthesis reports. | [Step 2](#fc-step-2-synthesis) |
| 3 | `floorplan` | Sizes the chip, places the I/O pins and builds the power grid. | [Step 3](#fc-step-3-floorplan) |
| 4 | `place` | Places the cells and optimizes the design. | [Step 4](#fc-step-4-place) |
| 5 | `cts` | Builds the clock tree. The adder has no clock, so for the adder this step does nothing. | [Step 5](#fc-step-5-cts) |
| 6 | `route` | Draws the wires. | [Step 6](#fc-step-6-route) |
| 7 | `finish` | Fills the gaps between the cells with filler cells. This is the final layout. | [Step 7](#fc-step-7-finish) |
| 8 | `outputs` | Writes the final netlist, SDF, SDC, SPEF, DEF and GDS files. | [Step 8](#fc-step-8-outputs) |

A step that finished correctly ends with a line like `LAB4-STEP-DONE: synthesis`. If you see `*** synthesis failed - see logs/...` instead, go to [4.4](#44-if-something-goes-wrong).

### 4.3 Look at the layout

Each step saves the design as a *stage*. To open a stage in the FC GUI:

```
make DESIGN=fa_4bit view STAGE=final
```

When you are done looking, close the GUI and type `exit` in the terminal.

**For your lab report:** take a screenshot of the `final` stage of the adder.

You can open the other stages too: `elaborated`, `synthesized`, `floorplan`, `placed`, `cts` and `routed`. The [details of each step](#a5-the-eight-steps) say what to look for. Reports are in `reports/<design>/`, and the output files are in `outputs/<design>/`.

### 4.4 If something goes wrong

- **`*** <step> failed - see logs/...`**: open that log and search for `Error:`. The first error is usually the real cause. Fix it and run only that step again.
- **`fc_shell: command not found`**: run `source env.sh` in this terminal. If it prints `MISSING`, fix `FC_HOME` (see 4.1).
- **`Cannot find block ...` or `Error: problem in open_lib`**: the step before this one was not run, or it failed, for this design. Run the steps in order.
- **The log shows the wrong design**: you left out `DESIGN=...` or mistyped it. Without it, `make` uses `fa_4bit`. Run the step again with the right `DESIGN=`.
- **The GUI does not open**: you need VNC or `ssh -X`.
- **License errors**: another student is using the license. Wait a minute and try again.
- **To start over**: `make clean` deletes all results, for both designs. Then start again from `elaborate`.


## Lab4-Week2 : Synthesis of a GCD design.

First you need to download the relevant verilog files. It is recommended that you create a new directory dedicated to GCD.

```
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/gcd_ctrl.v
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/gcd_dpath.v
wget https://raw.githubusercontent.com/sheldonucr/ucr-eecs168-lab/master/lab4/gcd_toplevel.v
```

Then you can follow the instructions with Design Compiler again, except some changes covered below.

### Design Compiler and Fusion Compiler for GCD

GCD requires clock and you also need to synthesize clock tree. For your GCD, every step is __the same as above 4-bit full adder steps__ from RTL to Layout except the following extra steps.

###### Design Compiler Changes for GCD (you need to follow above 4-bit fulladder example for this step except the following extra steps)

- For analyze, you need to use the command for multiple verilog file
```
analyze -format verilog "gcd_ctrl.v gcd_dpath.v gcd_toplevel.v"
```

- For elaborate, you can use top-level design block name
```
elaborate "gcdGCDUnit_rtl"
```




- After `check_design` in Design Compiler, you need to build clock period constraint as extra step before compile
```
create_clock clk -name ideal_clock1 -period 1
```

- Instead of `compile` in Design Compiler, we use a more advanced version (`compiler_ultra`).	
```	
compile_ultra	
```

Let's get some timing, area, power reports from `Design Compiler`. After `compile_ultra` step, you need to have more steps to generate report

Let's see timing report.

```
report_timing -transition_time -nets -attributes -nosplit
```

Then you can see timing report.

```
Information: Updating design information... (UID-85)

****************************************
Report : timing
        -path full
        -delay max
        -nets
        -max_paths 1
        -transition_time
Design : gcdGCDUnit_rtl
Version: K-2015.06-SP4
Date   : Mon Mar  5 14:06:38 2018
****************************************

Operating Conditions: TYPICAL   Library: saed90nm_typ
Wire Load Model Mode: top

  Startpoint: GCDdpath0/A_reg_reg[4]
              (rising edge-triggered flip-flop clocked by ideal_clock1)
  Endpoint: GCDdpath0/A_reg_reg[9]
            (rising edge-triggered flip-flop clocked by ideal_clock1)
  Path Group: ideal_clock1
  Path Type: max

Attributes:
    d - dont_touch
    u - dont_use
   mo - map_only
   so - size_only
    i - ideal_net or ideal_network
  inf - infeasible path

  Point                                       Fanout     Trans      Incr       Path      Attributes
  ---------------------------------------------------------------------------------------------------------
  clock ideal_clock1 (rise edge)                                    0.00       0.00
  clock network delay (ideal)                                       0.00       0.00
  GCDdpath0/A_reg_reg[4]/CLK (DFFARX1)                    0.00      0.00       0.00 r
  GCDdpath0/A_reg_reg[4]/Q (DFFARX1)                      0.04      0.24       0.24 f
  result_bits_data[4] (net)                     5                   0.00       0.24 f
  U153/QN (NAND2X1)                                       0.04      0.03       0.28 r
  n294 (net)                                    2                   0.00       0.28 r
  U251/QN (INVX0)                                         0.03      0.03       0.31 f
  n183 (net)                                    2                   0.00       0.31 f
  U133/QN (NAND2X0)                                       0.06      0.04       0.35 r
  n149 (net)                                    1                   0.00       0.35 r
  U252/QN (NAND2X1)                                       0.05      0.04       0.39 f
  n314 (net)                                    3                   0.00       0.39 f
  U253/QN (NAND2X2)                                       0.03      0.02       0.41 r
  n153 (net)                                    1                   0.00       0.41 r
  U258/QN (NAND2X1)                                       0.03      0.03       0.44 f
  n154 (net)                                    1                   0.00       0.44 f
  U259/Q (AO21X1)                                         0.04      0.08       0.52 f
  n227 (net)                                    4                   0.00       0.52 f
  U177/Q (LSDNX1)                                         0.04      0.08       0.60 f
  n308 (net)                                    2                   0.00       0.60 f
  U320/Q (AO21X1)                                         0.03      0.09       0.69 f
  n233 (net)                                    1                   0.00       0.69 f
  U322/Q (XOR2X1)                                         0.04      0.12       0.81 r
  n234 (net)                                    1                   0.00       0.81 r
  U140/QN (NAND2X0)                                       0.05      0.04       0.84 f
  n238 (net)                                    1                   0.00       0.84 f
  U324/QN (NAND4X0)                                       0.07      0.04       0.88 r
  n91 (net)                                     1                   0.00       0.88 r
  GCDdpath0/A_reg_reg[9]/D (DFFARX1)                      0.07      0.00       0.88 r
  data arrival time                                                            0.88

  clock ideal_clock1 (rise edge)                                    1.00       1.00
  clock network delay (ideal)                                       0.00       1.00
  GCDdpath0/A_reg_reg[9]/CLK (DFFARX1)                              0.00       1.00 r
  library setup time                                               -0.12       0.88
  data required time                                                           0.88
  ---------------------------------------------------------------------------------------------------------
  data required time                                                           0.88
  data arrival time                                                           -0.88
  ---------------------------------------------------------------------------------------------------------
  slack (MET)                                                                  0.00

```

You can go to terminal/output window and copy above report and paste into your lab report for timing analysis.

Next, we can see area report

```
report_area -nosplit -hierarchy
```

then, you can see the report
```
****************************************
Report : area
Design : gcdGCDUnit_rtl
Version: K-2015.06-SP4
Date   : Mon Mar  5 14:07:59 2018
****************************************

Library(s) Used:

    saed90nm_typ (File: /usr/local/synopsys/pdk/SAED90_EDK/SAED_EDK90nm_REF/references/ChipTop/ref/saed90nm_fr/LM/saed90nm_typ.db)

Number of ports:                           54
Number of nets:                           384
Number of cells:                          317
Number of combinational cells:            283
Number of sequential cells:                34
Number of macros/black boxes:               0
Number of buf/inv:                         34
Number of references:                      30

Combinational area:               1995.864012
Buf/Inv area:                      199.999007
Noncombinational area:            1081.958015
Macro/Black Box area:                0.000000
Net Interconnect area:      undefined  (No wire load specified)

Total cell area:                  3077.822028
Total area:                 undefined

Hierarchical area distribution
------------------------------

                                  Global cell area          Local cell area
                                  ------------------  ----------------------------
Hierarchical cell                 Absolute   Percent  Combi-     Noncombi-  Black-
                                  Total      Total    national   national   boxes   Design
--------------------------------  ---------  -------  ---------  ---------  ------  ---------
gcdGCDUnit_rtl                    3077.8220    100.0  1995.8640  1081.9580  0.0000  gcdGCDUnit_rtl
--------------------------------  ---------  -------  ---------  ---------  ------  ---------
Total                                                 1995.8640  1081.9580  0.0000


```

You can go to terminal/output window and copy above report and paste into your lab report for area analysis.

Third, you can see power analysis,

```
report_power -nosplit -hierarchy
```

Then, you can see power report for each block for Switching/Dynamic/Leaking Powers

```
****************************************
Report : power
        -hier
        -analysis_effort low
Design : gcdGCDUnit_rtl
Version: K-2015.06-SP4
Date   : Sat Mar  5 08:26:58 2016
****************************************


Library(s) Used:

    saed90nm_typ (File: /usr/local/synopsys/pdk/SAED90_EDK/SAED_EDK90nm_REF/references/ChipTop/ref/saed90nm_fr/LM/saed90nm_typ.db)


Operating Conditions: TYPICAL   Library: saed90nm_typ
Wire Load Model Mode: top


Global Operating Voltage = 1.2
Power-specific unit information :
    Voltage Units = 1V
    Capacitance Units = 1.000000pf
    Time Units = 1ns
    Dynamic Power Units = 1mW    (derived from V,C,T units)
    Leakage Power Units = 1pW


--------------------------------------------------------------------------------
                                       Switch   Int      Leak     Total
Hierarchy                              Power    Power    Power    Power    %
--------------------------------------------------------------------------------
gcdGCDUnit_rtl                            0.140    0.926 1.06e+07    1.077 100.0
  GCDctrl0 (gcdGCDUnitCtrl)            9.74e-03 5.17e-02 5.34e+05 6.20e-02   5.8
  GCDdpath0 (gcdGCDUnitDpath_W16)         0.130    0.875 1.01e+07    1.015  94.2
```
You can go to terminal/output window and copy above report and paste into your lab report for power analysis.

For more information of standard cell area report, you need to type the following command

```
report_reference -nosplit -hierarchy
```

```
Information: Updating graph... (UID-83)

****************************************
Report : reference
Design : gcdGCDUnit_rtl
Version: K-2015.06-SP4
Date   : Mon Mar  5 14:11:39 2018
****************************************

Attributes:
    b - black box (unknown)
   bo - allows boundary optimization
    d - dont_touch
   mo - map_only
    h - hierarchical
    n - noncombinational
    r - removable
    s - synthetic operator
    u - contains unmapped logic

Reference          Library       Unit Area   Count    Total Area   Attributes
-----------------------------------------------------------------------------
AND2X1             saed90nm_typ     7.445000       1     7.445000
AO21X1             saed90nm_typ    10.138000       1    10.138000
AO221X1            saed90nm_typ    12.902000       4    51.608002
AO222X1            saed90nm_typ    14.746000      20   294.920006
DFFARX1            saed90nm_typ    32.256001      32  1032.192017 n
DFFX1              saed90nm_typ    24.882999       2    49.765999 n
FADDX1             saed90nm_typ    29.490999      11   324.400991 r
INVX0              saed90nm_typ     5.530000       9    49.770002
ISOLANDX1          saed90nm_typ     7.373000       4    29.492001
ISOLORX1           saed90nm_typ     7.387000       4    29.548000
MUX21X1            saed90nm_typ    11.059000       4    44.236000
NAND2X0            saed90nm_typ     5.443000      47   255.820992
NAND3X0            saed90nm_typ     7.373000      17   125.341002
NAND4X0            saed90nm_typ     8.294000       3    24.881999
NOR2X0             saed90nm_typ     5.530000       7    38.710001
NOR3X0             saed90nm_typ     8.294000       2    16.587999
NOR4X0             saed90nm_typ     9.216000       4    36.863998
OA21X1             saed90nm_typ     9.216000       3    27.647999
OA22X1             saed90nm_typ    11.059000      19   210.121000
OA221X1            saed90nm_typ    12.902000       1    12.902000
OR4X1              saed90nm_typ    10.152000       1    10.152000
XNOR2X1            saed90nm_typ    13.824000       1    13.824000
-----------------------------------------------------------------------------
Total 22 references                                  2696.369010
```

You can go to terminal/output window and copy above report and paste into your lab report for standard-cell area analysis.


Finally, you can get some detail rtl design resource report.

```
report_resources -nosplit -hierarchy
```

Then, the report is like below.

```
****************************************
Report : resources
Design : gcdGCDUnit_rtl
Version: K-2015.06-SP4
Date   : Mon Mar  5 14:12:48 2018
****************************************


Resource Report for this hierarchy in file ./gcd_dpath.v
=============================================================================
| Cell           | Module         | Parameters | Contained Operations       |
=============================================================================
| sub_x_2        | DW01_sub       | width=16   | GCDdpath0/sub_45 (gcd_dpath.v:45) |
| lt_x_3         | DW_cmp         | width=16   | GCDdpath0/lt_51 (gcd_dpath.v:51) |
=============================================================================


Implementation Report
===============================================================================
|                    |                  | Current            | Set            |
| Cell               | Module           | Implementation     | Implementation |
===============================================================================
| sub_x_2            | DW01_sub         | apparch (area)     |                |
| lt_x_3             | DW_cmp           | apparch (area)     |                |
===============================================================================

```

- When you write a synthesized file and ddc file, you need to have a `-hierarchy` option

```
write -format ddc -hierarchy -output "gcdGCDUnit_rtl_synthesized.ddc"
```

```
write -f verilog -hierarchy -output "gcdGCDUnit_rtl_synthesized.v"
```
- Also, remember to write the sdc file

```
write_sdc -nosplit "gcdGCDUnit_const.sdc"
```


###### Fusion Compiler for GCD

The layout of GCD is made with Fusion Compiler, in the same `lab4_fc` folder as the adder in [Part 4](#lab4-week1-part-4-fusion-compiler-fc-from-rtl-to-layout). You do not need any new files: the GCD Verilog files and settings are already in the package (`rtl/` and `designs/gcd.tcl`).

In a new terminal, load the tool first:

```
cd ~/eecs168/lab4-rtl/lab4_fc
source env.sh
```

Run the same 8 steps as for the adder, now with `DESIGN=gcd`, one at a time:

```
make DESIGN=gcd elaborate
make DESIGN=gcd synthesis
make DESIGN=gcd floorplan
make DESIGN=gcd place
make DESIGN=gcd cts
make DESIGN=gcd route
make DESIGN=gcd finish
make DESIGN=gcd outputs
```

Do not leave out `DESIGN=gcd`: without it, `make` runs the adder.

What is different from the adder (all set in `designs/gcd.tcl`):

- three RTL files, with top module `gcdGCDUnit_rtl`
- a real clock: `clk` with a 1 ns period, the same as `create_clock clk -name ideal_clock1 -period 1` in DC. So the `cts` step now builds a clock tree.
- 30 µm between the core and the die edge, instead of 20 µm

What each step does is the same as for the adder: see the table in [Part 4.2](#42-run-the-flow) and its **Details** links.

Look at the final layout and take a screenshot of it for your lab report:

```
make DESIGN=gcd view STAGE=final
```

The `outputs` step writes the post-layout files to `outputs/gcd/`: `gcdGCDUnit_rtl.output.v`, `.output.sdf`, `.output.sdc`, `.output.spef`, `.def` and `.gds`. FC writes the wire parasitics as SPEF. ICC's SBPF format does not exist in FC.

FC checks GCD timing at a slow corner, so a small negative slack for the 1 ns clock is possible and is not a mistake in your flow ([why](#a6-about-gcd-timing)). If a step fails, see [Part 4.4](#44-if-something-goes-wrong).




## Lab4 Logistics

### Objective

In this tutorial, you will learn how to do RTL (register transfer level) design to build your circuit with HDL (hardware description language) for EDA (electronic design automation)


In this lab4, we introduce Synopsys RTL design toolkit, which are VCS, Design Compiler, Fusion Compiler, VCS RTL Verification solution.

### Deliverables for your lab report.

* Name, SID, Session(021,022,023), ENGR ID, UCR NetID

---- week1 checkoff from here

  * Simulation result of example counter.

  * The result of gate-level for 4-bit full adder, fa_4bit_synthesized.v

  * Final layout of the 4-bit full adder from Fusion Compiler (screenshot of the `final` stage, see [Part 4.3](#43-look-at-the-layout)).

---- until here for week1 check off

---- week 2 checkoff from here

  * Final layout of GCD from Fusion Compiler (screenshot of the `final` stage, see [Fusion Compiler for GCD](#fusion-compiler-for-gcd)).

  * 5 design compiler report (timing, power, area, reference, and resource)
  
---- until here for week 2 check off

* Some of the issues if you have (One paragraph)

### What to submit

* Lab report (PDF format)

file name should be following

`lab4-[My UCR NET ID].pdf`

for example, my UCR Net ID is `tkim049`, so filename should be

`lab4-tkim049.pdf`

* Tar and Zip your design folder you made

`cd ~/eecs168/lab4-rtl` or you made

`tar -cvzf lab4-[My UCR NET ID].tgz --exclude=lab4_fc.tgz --exclude=ref_data --exclude='*.dlib' ./`

(`--exclude` leaves out the Fusion Compiler package, its libraries and the design databases. They are large and we already have them.)

for example, my ucr Net ID is `tkim049`, so do like following

`tar -cvzf lab4-tkim049.tgz --exclude=lab4_fc.tgz --exclude=ref_data --exclude='*.dlib' ./`

* You need to submit two files (\*.pdf, \*.tgz) in iLearn

### Lab Report Due

* All sessions: by 11pm on 3/16

### Checkoff

* First week: Refer above deliverables

* Second week: Refer above deliverables



## Appendix: Fusion Compiler Flow in Detail (optional)

This appendix explains the Fusion Compiler flow that you run for the adder in Part 4 and for GCD in week 2. You do not need it to finish the lab. Read it after you have run the flow, or whenever you want to know what a step is doing. Each step section ends with links back to both flows.

### A.1 Background

The first job of a Place and Route (P&R) tool is to decide where each gate goes on the chip (placement). It groups related gates together to keep wires short and to avoid crowded areas. While it does this, it works on the critical path: it resizes gates, inserts buffers, and may even re-synthesize small parts of the logic. Then it routes the wires between the gates. P&R tools also build the clock tree, the power network and the floorplan of the block.

FC also does synthesis. Its `compile_fusion` command does the job of Design Compiler's `compile`. So FC runs the whole flow, from your RTL to the final layout. It synthesizes the RTL again by itself, and you can compare its synthesis reports with your DC reports from Part 3.

FC reads cell libraries in its own format, NDM. These exist for the SAED 32 nm technology, so FC uses SAED32 instead of the SAED 90 nm libraries of Part 3. Cell names, areas and delays are therefore different from your DC results.

### A.2 What is in the package

```
lab4_fc/
├── env.sh             tool path (source it in every new terminal)
├── Makefile           one target per step
├── rtl/               fa_4bit.v, gcd_ctrl.v, gcd_dpath.v, gcd_toplevel.v
├── designs/           one settings file per design
│   ├── fa_4bit.tcl
│   └── gcd.tcl
├── fc/                Fusion Compiler scripts, one per step
│   ├── setup.tcl          libraries and common settings
│   ├── constraints.tcl    clock and I/O timing
│   ├── 01_elaborate.tcl
│   ├── 02_synthesis.tcl
│   ├── 03_floorplan_pg.tcl
│   ├── 04_place.tcl
│   ├── 05_cts.tcl
│   ├── 06_route.tcl
│   ├── 07_finish.tcl
│   ├── 08_outputs.tcl
│   └── view.tcl           opens a saved stage in the GUI
└── ref_data/          SAED32 NDM libraries, tech file, TLU+ files
```

Every script is short. Its header lists the DC or ICC commands it replaces.

### A.3 How the flow works

Each step reads the stage saved by the step before it and saves a new one:

| # | Step | Reads stage | Saves stage |
| --- | --- | --- | --- |
| 1 | `elaborate` | – (reads the RTL) | `elaborated` |
| 2 | `synthesis` | `elaborated` | `synthesized` |
| 3 | `floorplan` | `synthesized` | `floorplan` |
| 4 | `place` | `floorplan` | `placed` |
| 5 | `cts` | `placed` | `cts` |
| 6 | `route` | `cts` | `routed` |
| 7 | `finish` | `routed` | `final` |
| 8 | `outputs` | `final` | – (writes output files) |

A *stage* is a saved copy of the design at one point in the flow. All stages are kept in the design library, `<top>.dlib/`.

Every step does the same four things:

1. starts `fc_shell` and runs one script from `fc/`
2. opens the stage saved by the step before
3. does its work and writes reports to `reports/<design>/`
4. saves the result as a new stage

Everything FC prints is also saved in `logs/<design>/`, one log file per step. A step that finished correctly ends with two lines like these:

```
Step 2 done: block fa_4bit/synthesized
LAB4-STEP-DONE: synthesis
```

A step cannot start until the stage it reads has been saved. If a step fails, the stages saved before it are kept, so you only need to run that step again. Running `elaborate` again is different: it creates a new, empty design library, so after it you must run all the later steps again.

The steps take their settings from three files:

- `designs/<design>.tcl`: what is different for each design (top module, RTL files, clock, space around the core)
- `fc/setup.tcl`: library paths and settings shared by both designs
- `fc/constraints.tcl`: the timing constraints, used in step 2

### A.4 The two designs

Each `make` step starts a new, separate Fusion Compiler session. FC reads the script for that step, does the work, saves the result and exits. Nothing is remembered between sessions except what was saved in the design library. This is why every `make` command needs `DESIGN=...`. If you leave it out, `make` uses `fa_4bit`.

The design name selects two things:

- **The settings file** `designs/<DESIGN>.tcl`: which RTL files to read, the top module, the clock and the core-to-die spacing. The scripts in `fc/` are shared by both designs. Only this file is different.
- **The design library** `<top>.dlib`: FC's database for the design. Every step opens the stage saved by the previous step from this library and saves a new stage into it.

The settings of the two designs:

| Setting | `fa_4bit` | `gcd` |
| --- | --- | --- |
| Top module | `fa_4bit` | `gcdGCDUnit_rtl` |
| RTL files | `rtl/fa_4bit.v` | `rtl/gcd_ctrl.v`, `rtl/gcd_dpath.v`, `rtl/gcd_toplevel.v` |
| Clock | none (a virtual clock with a 2.0 ns period is used for timing) | `clk`, 1.0 ns (DC: `create_clock clk -name ideal_clock1 -period 1`) |
| Space between core and die edge (`IO2CORE`) | 20 µm (ICC: `-*_io2core 20`) | 30 µm (ICC: `-*_io2core 30`) |

The two designs never overwrite each other. Each has its own design library (`fa_4bit.dlib`, `gcdGCDUnit_rtl.dlib`) and its own subfolder under `logs/`, `reports/` and `outputs/`. To check which design a step worked on, look near the top of its log. Every step prints a line like:

```
Lab4 FC setup: DESIGN=gcd TOP=gcdGCDUnit_rtl LIB=gcdGCDUnit_rtl.dlib ...
```

### A.5 The eight steps

In this section, `<design>` is `fa_4bit` or `gcd`, and `<top>` is its top module, `fa_4bit` or `gcdGCDUnit_rtl`.

#### FC Step 1: elaborate

Reads the RTL. Command: `make DESIGN=<design> elaborate`. Script: `fc/01_elaborate.tcl`.

**Inputs**

- the RTL files of the design (listed in `designs/<design>.tcl`)
- `ref_data/tech/saed32nm_1p9m.tf`: the SAED32 technology file. It defines the 9 metal layers and their design rules.
- `ref_data/CLIBs/saed32_hvt.ndm`, `saed32_lvt.ndm`, `saed32_rvt.ndm`: the standard-cell libraries

**What it does**

1. `create_lib` creates the design library `<top>.dlib` from the technology file and the cell libraries. In DC you did this by setting the link and target libraries.
2. `analyze` checks the Verilog syntax.
3. `elaborate` turns the RTL into generic logic. This logic is not yet built from SAED32 cells.
4. `link_block` connects every module instance to its definition. For GCD, this links the control and datapath modules under the top module `gcdGCDUnit_rtl`.
5. `check_design` and `check_netlist` look for problems in the design, such as unconnected pins or a module instance whose ports do not match its definition.

**Outputs**

- stage `elaborated`
- `reports/<design>/01_check_design.rpt`

**Look at**

- The terminal. Warnings from `analyze` and `elaborate` about the RTL appear here, with file name and line number.
- `01_check_design.rpt`.

**Replaces** DC: File → Setup, `analyze`, `elaborate`, `link`, `check_design`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 2: synthesis

Synthesizes the RTL into gates. Command: `make DESIGN=<design> synthesis`. Script: `fc/02_synthesis.tcl`, which also runs `fc/constraints.tcl`.

**Inputs**

- stage `elaborated`
- the TLU+ files in `ref_data/tech/` (`saed32nm_1p9m_Cmax.lv.tluplus`, `saed32nm_1p9m_Cmin.lv.tluplus` and the `.map` file). They model the resistance and capacitance of wires.
- `CLOCK_PORT` and `CLOCK_PERIOD` from `designs/<design>.tcl`
- the timing constraints in `fc/constraints.tcl`

**What it does**

1. Reads the TLU+ files, so FC can estimate wire delays.
2. Sets up two timing *corners*:
   - `ss_125c`: slow cells, 0.95 V, 125 °C. Used to check **setup**: is the logic fast enough?
   - `ff_m40c`: fast cells, 1.16 V, −40 °C. Used to check **hold**: is any path too fast?
3. Applies the constraints. Inputs arrive 20% of a clock period after the clock edge, and outputs must be ready 20% of a period before the next edge. The clock uncertainty is 0.1 ns.
   - `fa_4bit` has no clock pin, so a *virtual clock* `vclk` with a 2.0 ns period is used. It exists only for timing. Every input → output path must take less than about 2.0 − 0.4 − 0.4 − 0.1 = 1.1 ns.
   - `gcd` gets a real clock, `clk`, with a 1.0 ns period on its `clk` port.
4. `compile_fusion -to logic_opto` maps the design to SAED32 cells and optimizes it. `compile_fusion` replaces both `compile` and `compile_ultra`. It can run all the way to a placed design. Here it stops after logic optimization, so the floorplan and power grid can be built first.
5. Writes the synthesis reports and the gate-level netlist.

**Outputs**

- stage `synthesized`
- `outputs/<design>/<top>_synthesized.v`: the gate-level netlist
- in `reports/<design>/`: `02_syn_timing.rpt`, `02_syn_area.rpt`, `02_syn_power.rpt`, `02_syn_reference.rpt`, `02_syn_resources.rpt`, `02_syn_qor.rpt`

**Look at**

- The terminal, while `compile_fusion` runs. It prints its progress as it maps and optimizes the design.
- The netlist. Its cells come from the SAED32 libraries, for example `FADDX1_RVT`. FC can pick cells from three libraries with different threshold voltages (RVT, LVT, HVT), so you may also see `_LVT` and `_HVT` cells. GCD has registers, so its netlist also has flip-flops: cells whose names start with `DFF`.
- `02_syn_timing.rpt`: the slowest path and its slack. For GCD, this is a path from one register to another.
- `02_syn_area.rpt`: the total cell area. Step 3 uses it to size the core.
- Compare these reports with your DC reports from Part 3. Remember that the library is different (32 nm instead of 90 nm).

**Replaces** DC: `create_clock`, `compile` / `compile_ultra`, `report_*`, `write -format verilog`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 3: floorplan

Floorplan and power grid. Command: `make DESIGN=<design> floorplan`. Script: `fc/03_floorplan_pg.tcl`.

**Inputs**

- stage `synthesized`
- `IO2CORE` from `designs/<design>.tcl`: the space between the core and the die edge (20 µm for `fa_4bit`, 30 µm for `gcd`)
- from `fc/setup.tcl`:
  - `CORE_UTIL` = 0.7, the share of the core that cells should fill
  - `MIN_CORE_SIDE` = 50 µm, the core size used when a design is too small for `CORE_UTIL`
  - for the IR-drop analysis: a power budget of 10 mW at 1.05 V

**What it does**

1. Creates the `VDD` and `VSS` nets and connects the power pins of every cell to them.
2. Sizes the core. Normally the core is made just big enough for the cells to fill 70% of it. The adder has only a handful of cells, so that core would be smaller than one strap of the power mesh. For a design this small, the script makes a fixed 50 µm × 50 µm core instead.
3. Places the I/O pins on the die edge, on metal layers M3 to M6.
4. Places the cells roughly (`create_placement -floorplan`), as a first guess.
5. Builds the power grid with `compile_pg`. The grid has three levels (see below).
6. Checks the power grid for broken connections, design-rule violations and missing vias.
7. Runs `analyze_power_plan`, FC's IR-drop analysis.

The three levels of the power grid:

1. **M7/M8 mesh.** Wide horizontal straps on M7 and vertical straps on M8 over the whole core. This is the main supply backbone.
2. **M2 stripes.** Thin vertical stripes that connect the M7 mesh down to the cell rails.
3. **M1 rails.** The VDD/VSS rails along every row of standard cells.

ICC's `synthesize_fp_rail` built the power network for you. In FC you describe the grid yourself, and `compile_pg` builds it. `analyze_power_plan` does the same job as the `-power_budget` / `-voltage_supply` options of `synthesize_fp_rail`.

**Outputs**

- stage `floorplan`
- in `reports/<design>/`:
  - `03_pg_connectivity.rpt`, `03_pg_drc.rpt`, `03_pg_missing_vias.rpt`: power-grid checks
  - `03_pna_ir.rpt`: the IR-drop results printed by `analyze_power_plan`
  - `03_floorplan_design.rpt`, `03_floorplan_pg_strategies.rpt`: the floorplan and the power-grid recipe
- `pna_output/`: detailed IR-drop data

**Look at**

- The terminal line that starts with `Cell area`. For the adder it reads `Cell area ... um^2 -> fixed 50x50 um core`. A bigger design gets `-> core utilization ...` instead. Which one does GCD get?
- The three power-grid check reports.
- The IR-drop results. They are printed in the terminal near the end of the step and saved in `03_pna_ir.rpt`.
- The layout, `make DESIGN=<design> view STAGE=floorplan`: find the core area, the I/O pins on the die edge, and the three levels of the power grid.

**Replaces** ICC: `derive_pg_connection`, `create_floorplan`, `create_fp_placement`, `synthesize_fp_rail`, `commit_fp_rail`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 4: place

Placement. Command: `make DESIGN=<design> place`. Script: `fc/04_place.tcl`.

**Inputs**

- stage `floorplan`
- the routing layers M2–M9 (`fc/setup.tcl`). FC uses them to estimate the wires while it places the cells.

**What it does**

`place_opt` puts every cell on a legal spot in a row. It then optimizes the design for timing, design rules, area and power, and it spreads the cells out where the wiring would be too crowded. In ICC this took several commands.

**Outputs**

- stage `placed`
- in `reports/<design>/`: `04_place_qor.rpt`, `04_place_timing.rpt`, `04_place_area.rpt`, `04_place_power.rpt`, `04_place_congestion.rpt`, `04_place_legality.rpt`

**Look at**

- `04_place_timing.rpt`. Compare its slack with `02_syn_timing.rpt`. The cells now have real positions, so the wire estimates are better.
- `04_place_legality.rpt`: it should show no violations.
- The layout, `make DESIGN=<design> view STAGE=placed`: standard cells sitting in the rows.

**Replaces** ICC: `place_opt`, `optimize_fp_timing`, `psynopt`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 5: cts

Clock tree synthesis. Command: `make DESIGN=<design> cts`. Script: `fc/05_cts.tcl`.

**Inputs**

- stage `placed`
- `CLOCK_PORT` from `designs/<design>.tcl`
- the cells allowed in the clock tree, `NBUFFX*` buffers and `INVX*` inverters (`fc/setup.tcl`)

**What it does**

- **`fa_4bit`**: the adder has no clock, so there is no clock tree to build. The terminal shows `fa_4bit has no clock pin - no clock tree to build, skipping clock_opt.` The step only saves the block under the next stage name.
- **`gcd`**: `clock_opt -to route_clock` builds the clock tree. It inserts buffers and inverters on `clk` so that the clock reaches every flip-flop at nearly the same time. Then it routes the clock wires on M4–M5. The clock wires get extra width and spacing: wider wires have less resistance, and more space to the next wire means less noise coupled from it.

Before this step the clock was *ideal*: it reached every flip-flop at the same moment, with no delay. After this step it travels through real buffers and wires.

**Outputs**

- stage `cts`
- in `reports/<design>/`: `05_cts_qor.rpt`, `05_cts_timing.rpt`, and for `gcd` also `05_cts_clock_qor.rpt`

**Look at** (GCD)

- `05_cts_clock_qor.rpt`: the clock *skew* (the largest difference in clock arrival time between flip-flops) and *latency* (the delay from the clock pin to the flip-flops).
- `05_cts_timing.rpt`. Compare it with `04_place_timing.rpt`: the clock is no longer ideal.

**Replaces** ICC: `clock_opt -only_cts`, `route_zrt_group`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 6: route

Routing. Command: `make DESIGN=<design> route`. Script: `fc/06_route.tcl`.

**Inputs**

- stage `cts`
- `ref_data/tech/saed32nm_ant_1p9m.tcl`: the antenna rules of the technology

**What it does**

1. `route_auto` draws every signal wire in three passes:
   - global routing: picks the region each wire goes through
   - track assignment: puts each wire on a routing track
   - detailed routing: draws the exact wires and vias, and fixes design-rule violations
2. `route_opt` optimizes timing again, now that the real wires are known.
3. `check_routes` checks the wires for design-rule violations. `check_lvs` checks the layout for shorts and open nets.

**Outputs**

- stage `routed`
- in `reports/<design>/`: `06_route_qor.rpt`, `06_route_timing.rpt`, `06_route_power.rpt`, `06_route_drc.rpt`, `06_route_lvs.rpt`

**Look at**

- `06_route_drc.rpt` and `06_route_lvs.rpt`: they should show no violations.
- `06_route_timing.rpt`: the slack with real wires.
- The layout, `make DESIGN=<design> view STAGE=routed`: signal wires on M2 and above.

**Replaces** ICC: `route_opt -initial_route_only`, `route_opt -skip_initial_route`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 7: finish

Filler cells. Command: `make DESIGN=<design> finish`. Script: `fc/07_finish.tcl`.

**Inputs**

- stage `routed`
- the filler cells `SHFILL128_RVT`, `SHFILL64_RVT`, `SHFILL3_RVT`, `SHFILL2_RVT` and `SHFILL1_RVT` (`fc/setup.tcl`)

**What it does**

1. `create_stdcell_fillers` fills every empty spot in the rows with filler cells, largest first. Fillers keep the M1 power rails and the wells unbroken along each row.
2. Removes any filler that causes a design-rule violation.
3. `route_detail -incremental` fixes routing violations left around the fillers.
4. Checks the routing and runs the LVS check again.

**Outputs**

- stage `final`, the stage you take a screenshot of
- in `reports/<design>/`: `07_final_qor.rpt`, `07_final_timing.rpt`, `07_final_area.rpt`, `07_final_power.rpt`, `07_final_drc.rpt`, `07_final_lvs.rpt`

**Look at**

- `07_final_timing.rpt`: the final slack. Compare it with `02_syn_timing.rpt` and `04_place_timing.rpt`.
- `07_final_drc.rpt` and `07_final_lvs.rpt`: they should show no violations.
- The layout, `make DESIGN=<design> view STAGE=final`: filler cells now fill every gap in the rows.

**Replaces** ICC: `insert_stdcell_filler`, `route_opt -incremental`.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

#### FC Step 8: outputs

Output files. Command: `make DESIGN=<design> outputs`. Script: `fc/08_outputs.tcl`.

**Inputs**

- stage `final`

**What it does**

`change_names` renames nets and cells to legal Verilog names. Then the script writes the finished design in the formats other tools read.

**Outputs**, in `outputs/<design>/`:

| File | Contents | Used by |
| --- | --- | --- |
| `<top>.output.v` | post-layout gate-level netlist | simulation, timing analysis |
| `<top>.output.sdf` | delay of every cell and wire | timing simulation |
| `<top>.output.sdc` | the timing constraints | timing analysis (PrimeTime) |
| `<top>.output.spef` | resistance and capacitance of every wire | timing analysis |
| `<top>.def` | placement and routing | other place-and-route tools |
| `<top>.gds` | the full layout: every mask shape | the foundry, final DRC/LVS |

**Replaces** ICC: `change_names`, `write_verilog`, `write_sdf`, `write_sdc`, `extract_rc`, `write_parasitics`. FC extracts the wire parasitics by itself and writes them as SPEF. ICC's SBPF format does not exist in FC.

Back to: [Part 4.2 (adder)](#42-run-the-flow) · [Fusion Compiler for GCD](#fusion-compiler-for-gcd)

### A.6 About GCD timing

The DC part of this lab timed GCD at a typical corner of SAED90. FC checks setup at the *slow* corner of SAED32: 0.95 V and 125 °C. So a small negative slack for the 1 ns clock is possible, and it is not a mistake in your flow.

**Optional experiment.** Do this after you have taken your screenshots.

1. Keep a copy of the 1 ns results: `cp -r reports/gcd reports/gcd_1ns`
2. Change `CLOCK_PERIOD` in `designs/gcd.tcl` to 1.5.
3. Run the steps again from `synthesis` to `outputs`, one at a time. You do not need to run `elaborate` again, because the clock is only used from step 2 on.
4. Compare the timing and area reports in `reports/gcd/` with the ones in `reports/gcd_1ns/`.

### A.7 Where to find things

| Folder | Contents |
| --- | --- |
| `logs/<design>/` | full log of every step |
| `reports/<design>/` | reports per step: synthesis, timing, area, power, DRC, LVS, IR drop |
| `outputs/<design>/` | synthesized netlist, post-layout netlist, SDF, SDC, SPEF, DEF, GDS |
| `pna_output/` | IR-drop analysis data |
| `<top>.dlib/` | FC design library with every saved stage |
