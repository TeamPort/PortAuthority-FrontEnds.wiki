The C FrontEnd for PortAuthority is based around two stepping methods, _ptrace_ and the Remote GDB protocol.

Access to one or the other is gated by the binary being profiled. If the ELF file being tested identifies as either EM_AVR or EM_ARM the GDB Remote Protocol will be attempted. Otherwise local _ptrace_ calls will be used. AVR processors have no file system so this is a requirement for profiling. The 32-bit ARM implementation was based on use with the Raspberry Pi 3 Model B.

Most of the time, _ptrace_ will be used to profile an executable. Before the call to profileNative, some work is done to determine the sampling interval in case that option has been chosen by the user. An estimate of the instructions per interval is provided by the bogomips variable from cpuinfo. The research work of stepping and recording instructions happens inside the method profileNative.

The instruction recording methods fork around the configuration.sampling variable. When false, the program to profile is launched via posix_spawn and the process starts with PTRACE_ATTACH. From there it will set the initial break point specified by user options as either an entry function, address, or by default "main". Once set and hit the primary loop starts. There is some code just above this loop related to /proc/%d/maps. This is unfinished but intended to help support profiling .so files in the future.

The primary loop first gets the registers for the program being profiled in its halted state.