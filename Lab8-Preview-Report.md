### Topics
* Linux device driver
* GPIO and I2C

### Linux device driver
* **introduction**

 One of the many advantages of Linux operating systems is that its internals are open for all to view. The operating system, once a dark and mysterious area, can now be readily examined, understood, and modified by anybody with the requisite skills.

 Device drivers take on a special role in the Linux kernel. They are distinct “black boxes” that make a particular piece of hardware respond to a well-defined internal programming interface; they hide completely the details of how the device works. User activities are performed by means of a set of standardized calls that are independent of the specific driver; mapping those calls to device-specific operations that act on real hardware is then the role of the device driver. This programming interface is such that drivers can be built separately from the rest of the kernel and “plugged in” at runtime when needed.

 There are three different types of Linux device:

 * Character devices:
   A character (char) device is one that can be accessed as a stream of bytes (like a file); a char driver is in charge of implementing this behavior. Such a driver usually implements at least the open, close, read, and write system calls. The text console (/dev/console) and the serial ports (/dev/ttyS0 and friends) are examples of char devices, Char devices are accessed by means of filesystem nodes, such as /dev/tty1 and /dev/lp0.

 * Block devices:
   Like char devices, block devices are accessed by filesystem nodes in the /dev directory. A block device is a device (e.g., a disk) that can host a filesystem. In most Unix systems, a block device can only handle I/O operations that transfer one or more whole blocks, which are usually 512 bytes (or a larger power of two) bytes in length. Linux, instead, allows the application to read and write a block device like a char device—it permits the transfer of any number of bytes at a time. As a result, block and char devices differ only in the way data is managed
internally by the kernel. This difference is transparent to users.

 * Network interfaces:
   Any network transaction is made through an interface, that is, a device that is able to exchange data with other hosts. Usually, an interface is a hardware device, but it might also be a pure software device, like the loopback interface. A network interface is in charge of sending and receiving data packets, driven by the network subsystem of the kernel. A network driver knows nothing about individual connections; it only handles packets. Not being a stream-oriented device, a network interface isn’t easily mapped to a node in the filesystem, as /dev/tty1 is. The Unix way to provide access to interfaces is still by assigning a unique name to them (such as eth0), but that name
doesn’t have a corresponding entry in the filesystem. Instead of read and write, the kernel calls functions related to packet transmission.

* **Related parts of our lab**

 In this lab, we will use scull(Simple Character Utility for Loading Localities) as our char driver that acts on a memory area as though it were a device. We will perform the driver test on both host and Nitrogen6X.

* **Questions about the topic or our lab**

 No question about this topic now!