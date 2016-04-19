### Topics
* Source code debugger
* System emulator (e.g., QEMU)

### Source code debugger
* introduction

 A debugger or debugging tool is a computer program that is used to test and debug other programs. The code to be examined might alternatively be running on an instruction set simulator (ISS),allowing the debugger to halt when specific conditions are encountered. The drawbacks is that the process will be slower than executing the code directly. Some debuggers offer two modes of operation—full or partial simulation—to limit this impact.

 A "trap" occurs when the program cannot normally continue because of a programming bug or invalid data. For example, the program might have tried to use an instruction not available on the current version of the CPU... When the program "traps" or reaches a preset condition, the debugger can show the location in the original code if it is a source-level debugger or symbolic debugger. That is, we can see which line in our source code result in the bug. This kind of debugger commonly now seen in integrated development environments. If it is a low-level debugger or a machine-language debugger it shows the line in the machine code (program counter, registers etc.
 
 