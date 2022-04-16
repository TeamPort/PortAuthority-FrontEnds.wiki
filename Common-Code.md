# Common Directory
The code in the common directory applies to both the cfront and gdbfront projects. In addition to support for the command line arguments some important backend information is also processed by this code.

### Other Open Source Code
Specifically, instruction categorization *.json files for each supported architecture are stored here. This was based on xml data for x86 originally from here.
https://github.com/Barebit/x86reference

Disassembly support for x86 is provided by another project [libudis64](https://github.com/vmt/udis86).

Reading the json files is supported by [rapidjson](https://github.com/Tencent/rapidjson).

Demangling exported C++ function names is implemented by code from libiberty, internal to GCC.

### Alternative Architecture support