The C FrontEnd for PortAuthority is based around two stepping methods, _ptrace_ and the Remote GDB protocol.

### Front Matter
Access to one or the other is gated by the binary being profiled. If the ELF file being tested identifies as either EM_AVR or EM_ARM the GDB Remote Protocol will be attempted. Otherwise local _ptrace_ calls will be used. AVR processors have no file system so this is a requirement for profiling. The 32-bit ARM implementation was based on use with the Raspberry Pi 3 Model B.

Most of the time, _ptrace_ will be used to profile an executable. Before the call to profileNative, some work is done to determine the sampling interval in case that option has been chosen by the user. An estimate of the instructions per interval is provided by the bogomips variable from cpuinfo. The research work of stepping and recording instructions happens inside the method profileNative.

The instruction recording methods fork around the configuration.sampling variable. When false, the program to profile is launched via posix_spawn and the process starts with PTRACE_ATTACH. From there it will set the initial break point specified by user options as either an entry function, address, or by default "main". Once set and hit the primary loop starts. There is some code just above this loop related to /proc/%d/maps. This is unfinished but intended to help support profiling .so files in the future.

### Primary Loop
The primary loop first gets the registers for the program being profiled in its halted state. From here it checks to see whether or not it has halted on an exit address specified by the user. Next it checks to see if the address is in the range of the ELF file under test. Right not the program does not record instructions in external libraries.

Before recording instructions, the code checks for transition points between external libraries and for code it knows it should skip. An example of skippable code are instructions which are known to not single step properly in any debugger. If these checks pass, the loop starts the process of disassembling and recording the instruction. Global metrics like total instructions and memory accesses are also recorded.