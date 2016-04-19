### Topics
* Source code debugger
* System emulator (e.g., QEMU)

### Source code debugger
* introduction

 A debugger or debugging tool is a computer program that is used to test and debug other programs. The code to be examined might alternatively be running on an instruction set simulator (ISS),allowing the debugger to halt when specific conditions are encountered. The drawbacks is that the process will be slower than executing the code directly. That's the trade off must be paid!

 A "trap" occurs when the program cannot normally continue because of a programming bug or invalid data. For example, the program might have tried to use an instruction not available on the current version of the CPU... When the program "traps" or reaches a preset condition.

 A source code debugger (source level debugger) can show the programmer the line or expression in the source code that resulted this trap. This helps the programmer to analyse a program's behavior in the high-level terms like source-level flow control constructs, procedure calls, named variables, etc instead of machine instructions and memory locations. Source-level debugging also makes it possible to step through execution a line at a time and set source-level breakpoints. 
In order to support source-level debugging, the program must be compiled with this option enabled so that extra information is included in the executable code to identify the corresponding positions in the source code. GDB is a widely used example of a source-level debugger. 
  
 Alternatively, if it is a low-level debugger or a machine-language debugger it shows the line in the machine code (program counter, registers etc.
 
 