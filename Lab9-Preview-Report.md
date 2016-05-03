### Topics
* Programming microcontroller board

### Programming microcontroller board
* **introduction**

 A microcontroller is a small computer (SoC) on a single integrated circuit containing a processor core, memory, and programmable input/output peripherals. Program memory in the form of Ferroelectric RAM, NOR flash or OTP ROM is also often included on chip, as well as a typically small amount of RAM. Microcontrollers are designed for embedded applications, in contrast to the microprocessors used in personal computers or other general purpose applications consisting of various discrete chips.

 Some microcontrollers may use four-bit words and operate at clock rate frequencies as low as 4 kHz, for low power consumption. Other microcontrollers may serve performance-critical roles, where they may need to act more like a digital signal processor (DSP), with higher clock speeds and power consumption.

 Microcontroller programs must fit in the available on-chip memory, since it would be costly to provide a system with external, expandable memory. Compilers and assemblers are used to convert both high-level and assembly language codes into a compact machine code for storage in the microcontroller's memory. Depending on the device, the program memory may be permanent, read-only memory that can only be programmed at the factory, or it may be field-alterable flash or erasable read-only memory.

* **Related to our lab**

 In this lab, we will use Propeller, a multicore microcontroller from Parallax. The board we use is called Propeller BOE (Board of Education).

 The processor executes code in three ways:

 * Assembler: The CPU in the Cog reads the machine code from the 512KB of Cog RAM, executing operations directly.
 
 * Spin Interpreter: This reads a Spin token from shared 32K RAM via the Hub and executes the instructions. (Spin is Parallax’s high-level languagefor the Propeller.)

 * Propeller GCC: The Propeller GCC Compiler tool-chain is an open-source, multi-OS, and C/C++ compiler that targets the Parallax Propeller's unique multicore architecture. Large Memory Model (LMM) and Extended Memory Model (XMM) gives the developer the ability to write C or C++ programs that run faster than Spin or exceed Spin's 32 KB program size limit, respectively.

* **Question for the topics or our lab**

 No question about this topic now!

 




 