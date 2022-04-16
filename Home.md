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

Initially there was a prototype front end that made direct calls to a standard, prebuilt gdb executable. It works in roughly the same way and therefore shares input parameters with cfront. gdbfront is here mostly for historical purposes and reverse engineering. If gdbfront can step a program, cfront should be able to produce equivalent output. Slow profiling speed was a large motivator away from using the prebuilt executable directly in favor of writing a new tool with the same underlying technologies.
