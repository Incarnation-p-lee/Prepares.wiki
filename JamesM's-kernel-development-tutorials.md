###Boot
#####Multiboot
A standard to GRUB expects a kernel to comply, it is the way for the
bootloader to:

1. Know exactly what environment the kernel wants/needs when boot
2. Allow the kernel to query the environment it is in
3. Info bootloader how kernel loaded

To make kernel multiboot compatible, should add a header structure in your
kernel (header located at first 4KB of the kernel).

#####Calling Convention
Use __cdecl calling convention

1. All parameters to a function are on stack
2. Parameters pushed right-to-left
3. Return value in eax

---------------------------------
###The GDT and IDT
The GDT and IDT are descriptor tables. They are arrays of flags and bit values
describing the operation of either the segmentation system (GDT), or the interrupt
vector table(IDT).

#####GDT - The Global Descriptor Table
x86 architecture has two methods of memory protection and of providing virtual
memory, segmentation and paging.

#####Segmentation
Every memory access is evaluated with respect to a segment. The memory address is
added to the segment' base address, with the segmen length limits. The segment can
be thought as a window in the address space.

#####Paging
The address space is split into blocks (4KB), called page. Each page can be mapped
into physcial memory. Also unmapped.

The GDT table is a list of segment descriptors, with set up a flat memory model. The
segment window should start at 0x0 and extend to 0xFFFFFFFF. One thing a segment
can do that paging can't, setting the ring level.

#####The Ring Level
A ring level is a privilege level, 0 being the most privileged and 3 to be the lase.
Processes in ring 0 are running in kernel-mode, or supervisor-mode. As they can use
all instructions like sti and cli. Normally, ring 1 and ring 2 unused.

GRUB sets a GDT up for this case. x86 architecture has 6 segmentation register. Each holds an offset into the GDT.
They are:
```
cs -code segment, ds -data segment, es -extra segment
fs                gs                ss -stack segment
```
------------------------------

###screen
Kernel get booted by GRUB in text mode. screen is a framebuffer that controls a
screen of characters 80 * 25. 

The framebuffer is accessible just like normal RAM, at address 0xB8000. Which
dedicated video memory that has been memory-mapped via hardware into our linear
address space.

Each character represented in 16-bits, the offset form link (y * 80 + x) * 2.

A charactor is ASCII encoded, 8 bits for representing a charactor, and rest for
designating foreground and background colors, format as below:

```
15                       8            0
---------------------------------------
| background | foreground | character |
---------------------------------------
```

And color encoding 16 different types.

```
black-0      blue-1           green-2        cyan-3
red-4        magenta-5        brown-6        light_grey-7
dary_grey-8  light_blue-9     light_green-10 light_cyan-11
light_red-12 light_magneta-13 light_brown-14 white-15
```

VGA controller also has some ports on main I/O bus, from which you can send it
with specific instructions. It has a control register at 0x3D4 and a data
register at 0x3D5.

------------------------------
###Interrupt request and the programmable interval timer.

For communicating with external devices, polling and interrupting

#####Polling
Spin in a loop, occasionally checking if the device is ready.

#####Interrupts
When the device is ready it will cause a CPU interrupt, cause your handler to be run. Take interrupt for external devices. All devices that are interrupt-capable have a line connecting them to the PIC (programmable interrupt controller). The PIC is the only device that is directly connected to the CPU's interrupt pin.
It is used as a multiplexer, and has the ability to priorities between different interrupting devices. Sometime 8 lines PIC may not enough, and they daisy-chained another PIC, called master and slave.

```
Slave PIC ---------> Master PIC ---------> CPU interrupt pin
```

You can change the interrupt number it delivers for each IRQ line. This is referred to as remapping the PIC and is actually extremely useful. The default interrupt mapping are:

```
IRQ 0-7  --> INT 0x8-0xf
IRQ 8-15 --> INT 0x70-0x77 
```

This cause us somewhat the master IRQ mapping conflict with the interrupt numbers used by CPU to signal exception and fault. A normal thing to do is to remap the PICs:

```
IRQ 0-15 --> ISR 32-47
```

#####Interrupt Requests
Each PIC of these two have 8 inputs. When any of inputs is raised, the PIC set a bit internally tell one of the inputs need servicing. Then checks wheather that channel is masked or not, as well as there is an interrupt pending already. On the slave, this feeds IRQ 2 to the master and the master connected to the processor interrupt line.
When processor accepts the interrupt, the master checks which of these two PICs is responsible for answering, and supplies the interrupt number to the processor. The PIC that answeres look up the "vector offset" variable stored internally and adds the input line to form the requested interrupt number. After that the processor will look up the interrupt address and act accordingly.
    PIC are communicated with via the I/O bus. Each has a command port and a data port.

```
    Master command: 0x20, data: 0x21
    Slave  command: 0xa0, data: 0xa1
```

If no command is issued, the data port allows us to access the interrupt mask of PIC. Each PIC vector offset should be divisible by 8, as the low 3 bits for interrupt number of a particular interrupt 0-7. The only way to change the vector offset is to re-initialize.

```
In Real Mode:
              IRQ     Vector-offset    Interrupt-Number
Master PIC    0-7         0x8              0x8-0xf
Slave  PIC    8-15        0x70             0x70-0x77
```
In Protected Mode:
The IRQ 0-7 conflict with CPU exception. It is thus recommanded to remapping PIC so that IRQs use non-reserved vectors. For remapping 0-15 IRQ to interrupt-number 0x20-0x2F, we need to set the master PIC' offset to 0x20, and slave PIC' offset to 0x28.

#####End of Interrupt
The most common command issued to the PIC is the end of interrupt command. This issued to the PIC at the end of an IRQ-based interrupt rountine. If the IRQ comes from Master PIC, only Master PIC need to be issued. Or it is necessary to issue both PIC.

#####The PIT
The programmable interval timer is a chip connected to IRQ_0. It can interrupt the CPU at used-defined rate (18.2Hz ~ 1.1931 MHz). The PIT is the primary method used for implementing a system clock and the only way for implmenting multitasking.
The PIT has an internal clock about 1.1931 MHz. This clock signal is fed through a frequency divider. It has 3 channels.

```
Channel 0: the most useful, connected to IRQ_0
Channel 1: un-useful or not implemented, used to control refresh DRAM
Channel 3: controls the PC speaker
```
-----------------------------------

###Paging - Memory protection and virtual memory
#####Virtual Memory
Mapping the virtual memory address to physical memory, with a part of unmapped, if you try to access an unmapped part, the processor raise a page fault, the OS should catch it. The process can start with an exact location memory with Paging, as well as one processor cannot accidentally trample other processes'data or code.

Virtual memory of paging is wholly depenedent on hardware support, and cannot be emulated by software. The x86 architecture has such a thing called MMU (memory management unit), it handles all memory mappings due to segmentation and paging.

Paging can be a kind of implementation of virtual memory, as well as segmentation. Paging works by splitting the virtual address space into blocks called pages, almostly 4KB in size. Pages can then be mapped on to frame - equally sized blocks of physical memory.

#####Page entries
Each process normally has different set of page mappings, so that virtual memory space are independent of each other. For x86 architecture are fixed 4KB page size. Each page has a corresponding decriptor word, which tell the processor which frame is mapping to. Note That both page and frame must be aligned on *4KB* boundary.

```
Page entry layout
31            12 11    9 8    7  6   5  4    3   2     1    0
+---------------+-------+------+---+---+------+-----+-----+---+
| frame address | AVLIL | RSVD | D | A | RSVD | U/R | R/W | P |
+---------------+-------+------+---+---+------+-----+-----+---+

P:     set if the page is present in memory.
R/W:   set if that page is writable. This does not apply when in kernel mode.
U/S:   set if user-mode page.
A:     set if page has been accessed.
D:     set if page has been written to.
AVLIL: unused and available for kernel.
```

#####Page directory
Generate a table mapping each 4KB page to one 32-bits descriptor over a 4GB address space requires 4MB of memory. x86 architecture use a 2-tier system, and CPU gets told about a Page Directory, which is a 4KB large table, each entry of which points to a page table.

```
[Page directory] ---> [Page table 0000] --->   [Page table entry 0000]
                   ^                       |   [Page table entry 0001]
                   |                       |
                   |                       |-> [Page table entry 1023]
                   |1024
                   |
                   |
                   v  [Page table 1023]
```

#####Enable paging
Copy the location of your page directory into the CR3 register with physical address, then set the PG bit in the CR0 register.

#####32-bits Paging
CR3 structure in 32-bits paging are the same as pagin table entry.

#####Page fault
When a process does something the MMU does not like, a page fault interrupt is thrown.
1. Reading from or writing to an area of memory that is not mapped.
2. User-mode process try to write a read-only page.
3. User-mode process try to access kernel-only page.
4. The page table entry is corrupted, the reserved bits have been overwritten.
The paging fault interrupt is number 14 with error code. The error code gives quite bits
of information:

```
[Bit 0]: set if the fault was not for paging wasn't present. If unset, page wasn't present.
[Bit 1]: set if operation that caused the fault was a write, else it was read.
[Bit 2]: set if processor runs in use-mode when interrupted, or in kernel-mode.
[Bit 3]: set if the fault was caused by reserved bits being overwritten
[Bit 4]: set if fault occured during an instruction fetch
```

Also, the processor also gives another important information, the address that caused the fault in CR2 register. This can be overwriten by page fault handler.

####Frame allocation
If we map a page to a frame, we need some way of finding a free frame. It is wise to use bitset.

--------------------------------------------
###Heap
For performing some kind of dynamic memory allocation, with consistency
checking and debugging.

#####Data Structure
Index table with pointers to holes.
```
Heap index
+--------+---------+---------+---------+
| size 8 | size 10 | size 16 | size 64 | ......
|  Ptr   |   Ptr   |   Ptr   |   Ptr   |
+--------+---------+---------+---------+
```

There are two concepts, block and holes. Blocks are contiguous part of memory contains user data (such as malloc but
not free yet). Holes are blocks but are not in use.

For each hole there is a corresponding descriptor in a index table. The index table is always ordered ascending by the size of hole.

Blocks and holes each contain decriptive data, a header and a footer. The header contains the most information about the block, and the footer merely contains a pointer to the header.

```
+---------------------+---------------+----------------+
|       header        |               |     footer     |
+-------+------+------| useable space |-------+--------+
| magic | hole | size |               | magic | header |
+-------+------+------+---------------+-------+--------+
```

Magic number is for error checking of serial number.

#####Allocation
1. Search the index table to find the smallest hole that fit the request size.
   If fail to find the smallest hole, then
   1. Expand the heap space.
   2. If the index table is empty, then add new entry into it.
   3. else adjust the last header size and rewrite footer
2. Decide if the hole should be split into two parts
3. If the block should be page aligned, it should be create a new hole.
4. Write the new block's header and footer
5. If the hole was to be split into two parts, write a new hole into the index table.
6. Return the address of the block to user

#####Deallocation
Freeing may be a little tricky for efficiency. When free a block, look at what is immediately to the left (for 0 ~ 4GB, left to right). If that is a footer, which can be discovered from the value of magic number, then follow the pointer to header and query if is a block or hole.

If hole, we can rewrite the header size attribute and merge both into one hole, without any insertion operation on the index table. This is unifying left, also unifying right. After the footer, If we find a header there, checking if hole and identified magic number. Then we can use the size attribute to find its footer. And then rewrite footer pointer to
previous header. And remove its old entry from hole index and update it with new one.

At last of reclaiming space, if we are freeing the last block in the heap, then we can contract the size of the heap with one minimum heap size.

--------------------------------------

