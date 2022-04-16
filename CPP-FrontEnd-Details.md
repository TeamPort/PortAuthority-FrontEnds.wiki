The C FrontEnd for PortAuthority is based around two stepping methods, _ptrace_ and the Remote GDB protocol.

Access to one or the other is gated by the binary being profiled. If the ELF file being tested identifies as either EM_AVR or EM_ARM the GDB Remote Protocol will be attempted. Otherwise local _ptrace_ calls will be used. AVR processors have no file system so this is a requirement for profiling. The 32-bit ARM implementation was based on use with the Raspberry Pi 3 Model B.

Most of the time, _ptrace_ will be used to profile an executable.