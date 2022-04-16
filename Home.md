# PortAuthority-FrontEnds User Documentation
The PortAuthority front ends are intended to be used alongside the Analytics Engine. This project produces the input to that application. Many methods of extracting the analytical input have been tried and all are represented in the source in one form or another.

### Related Research
Portauthority: Integrating energy efficiency analysis into cross-platform development cycles via dynamic program analysis
BW Ford, Z Zong - Sustainable Computing: Informatics and Systems, 2021

Migrating Software from x86 to ARM Architecture: An Instruction Prediction Approach
BW Ford, A Qasem, J Tešić, Z Zong - 2021 IEEE International Conference on Networking …, 2021

A cost effective framework for analyzing cross-platform software energy efficiency
BW Ford, Z Zong - Sustainable Computing: Informatics and Systems, 2022

### Details
The primary extraction method is the C front end, cfront. This code is designed to single step an application using either the [GDB Remote Protocol](https://ftp.gnu.org/old-gnu/Manuals/gdb/html_node/gdb_129.html#SEC134) or through faster direct _ptrace_ calls on the host system. Look in the cpp folder for this source.

Initially there was a prototype front end that made direct calls to a standard, prebuilt gdb executable. It works in roughly the same way and therefore shares input parameters with cfront. gdbfront is here mostly for historical purposes and reverse engineering. If gdbfront can step a program, cfront should be able to produce equivalent output. Slow profiling speed was a large motivator away from using the prebuilt executable directly in favor of writing a new tool with the same underlying technologies. This program is kept in the gdb folder.

### cfront and gdbfront options

_--break_ <function>

Used to pass the name of a function to start profiling. The program being profiled will start and run naturally to this location before being stepped.

_--end_ <function>

Works identically to the break, translating a function name to a hardware address. However in this instance stepped execution will be halted at the resolved location.

_--break-at-address_ <0x____>

Hex address of the area to start profiling. Works well when function address resolution is not possible or desired. 

_--end-at-address_ <0x____>

Same as above but for the cut off point for profiling.

_--hit-count_ <count>

Resolved starting locations for profiling can be set to be skipped for a count in order to get to a more interesting part of an executable's lifecycle faster.

_--result_ <directory>

Results are put into multiple gzip files that increment sequentially. Using this parameter you can specify the output directory.

_--sample_

Used without additional parameters. Speeds up profiling.

_--arg_ <argument>

Used to pass arguments to the application being profiled.

### Other Front Ends

There are two other front ends, python and qemu. These are largely experimental. The python front end is intended for use with lldb and follows standard APIs to automated to use of that application. The goal was to come up with a solution where lldb is the preferred mechanism for debugging, like Apple products.

The qemu front end allows users to create the analytical input by executing their program through virtualization. This is less of a front end than a full fork of the qemu project targeted at aarch64. Its useful and fast, but under developed.