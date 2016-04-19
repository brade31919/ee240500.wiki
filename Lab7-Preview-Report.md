### Topics
* Source code debugger
* System emulator (e.g., QEMU)

### Source code debugger
* **introduction**

 A debugger or debugging tool is a computer program that is used to test and debug other programs. The code to be examined might alternatively be running on an instruction set simulator (ISS),allowing the debugger to halt when specific conditions are encountered. The drawbacks is that the process will be slower than executing the code directly. That's the trade off must be paid!

 A "trap" occurs when the program cannot normally continue because of a programming bug or invalid data. For example, the program might have tried to use an instruction not available on the current version of the CPU... When the program "traps" or reaches a preset condition.

 A source code debugger (source level debugger) can show the programmer the line or expression in the source code that resulted this trap. This helps the programmer to analyse a program's behavior in the high-level terms like source-level flow control constructs, procedure calls, named variables, etc instead of machine instructions and memory locations. Source-level debugging also makes it possible to step through execution a line at a time and set source-level breakpoints. 
In order to support source-level debugging, the program must be compiled with this option enabled so that extra information is included in the executable code to identify the corresponding positions in the source code. GDB is a widely used example of a source-level debugger. 
  
 Alternatively, if it is a low-level debugger or a machine-language debugger it shows the line in the machine code (program counter, registers etc.

* **Related parts of our lab**

 In this lab, we will use GDB (GNU debugger) as our source code debugger. It is a portable debugger that runs on many Unix-like systems and works for many programming languages, including Ada, C, C++, Objective-C, Free Pascal, Fortran, Java... GDB target processors (as of 2003) include: ARM, AVR, System/370, System 390, X86 and its 64-bit extension X86-64, Motorola 68000, MIPS... GDB does not contain its own GUI.

* **Questions about the topic or our lab**

 No question about this topic, currently!

### System emulator (e.g., QEMU)
* **introduction**

 A system emulator is a software emulating (imitate) another system (different operating system, CPUs) or device(cellphones, printers...). An emulator is useful in embedded system development since it allows us to test the environment of the device on the host with different CPU architecture or operating system.

* **Related parts of our lab**
 
 In this lab, we will use QEMU as our system emulator. Here are the details about QENU:

 QEMU is a hosted virtual machine monitor: It emulates CPUs (supports x86, x86_64, ARM, SPARC, SPARC64, PowerPC, PowerPC64, MIPS ,m68k, SH-4...) through dynamic binary translation and provides a set of device models, enabling it to run a variety of unmodified guest operating systems. It also can be used together with KVM in order to run virtual machines at near-native speed (requiring hardware virtualization extensions on x86 machines). QEMU can also be used purely for CPU emulation for user-level processes, allowing applications compiled for one architecture to be run on another.

 QEMU has multiple operating modes:

 * User-mode emulation
In this mode QEMU runs single Linux or Darwin/Mac OS X programs that were compiled for a different instruction set. System calls are thunked for endianness and for 32/64 bit mismatches. Fast cross-compilation and cross-debugging are the main targets for user-mode emulation.

 * System emulation
In this mode QEMU emulates a full computer system, including peripherals. It can be used to provide virtual hosting of several virtual computers on a single computer. it supports emulating several instruction sets, including x86, MIPS, 32-bit ARMv7, ARMv8, PowerPC, SPARC, ETRAX CRIS and MicroBlaze.

 * KVM Hosting
Here QEMU deals with the setting up and migration of KVM images. It is still involved in the emulation of hardware, but the execution of the guest is done by KVM as requested by QEMU.

 * Xen Hosting
QEMU is involved only in the emulation of hardware; the execution of the guest is done within Xen and is totally hidden from QEMU.
 
* **Questions about the topic or our lab**

 No question about this topic, currently!


 
 
 