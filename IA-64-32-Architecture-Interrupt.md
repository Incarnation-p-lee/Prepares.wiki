### Ovreall
System level architecture consist of a set of __registers__, __data structures__, and __instructions__ designed to support basic system level operations include but no limited to: 

1. Memory management
2. Interrupt and exception
3. Task management
4. Control of multiple

![System Level Registers and Data Structure](https://github.com/Incarnation-p-lee/Prepares/blob/master/images/System-level%20register%20and%20data%20structure.png)

### Interrupt
 
#####Interrupt, also known as exception, traps and gate or break-point.
1. An interrupt is an event which cause the processor to pause execution, save state, switch to a handler for this event
2. once that handler is complete, restore the state and resume execution of original task.
3. Three type of these events
   1. External device notifications
   2. Internal processor exceptions, processor exceptions. Or traps
      1. These two are hardware interrupts
      2. Processor exception occurs when processor met a problem.
         1. Like divide by zero, the interrupt handler for this exception enabled, and determinate how to handle it.
      3. Software triggered interrupts
         1. Interrupt that are caused by a program.
         2. It use a special interrupt instruction which cause the processor to behave as though a hardware interrupt occurs.
4. Why need interrupts
   1. Device notification
   2. Exception handling
   3. Pre-emption, multi-tasking
      1. One critical use of devices notification are time interrupt, when timer interrupt occurs at a set interval and allows kernel to pre-emption programs.
5. External/internal interrupt generated
   1. External
      1. Always devices notification caused by hardware.
      2. As lots of external devices with one interrupt signal line.
      3. An interrupt controller, always called Programming Interrupt Controllers, __PIC__.
   2. Internal
      1. An exception or software interrupt
      2. Caused by the internal hardware of the processor holding the interrupt line at signal level.
      3. The internal hardware interrupt are exception
   3. Software interrupt cause internal hardware interrupt as jump to system call.

##### Software design for dealing with interrupt
1. Always has two main task, configuration and handling.
   1. Configuration
      1. Specifying which function should be call, setup privilege levels…
   2. Handling, generally three steps
      1. Save any processor state or context information
      2. Actually handle the interrupt, may invoke a second stage.
      3. Restore anything saved in step 1.
   3. Mostly system, interrupt are assigned a vector (number) to refer to them.
      1. Actually indexes of a table which hold all configuration for each interrupts
      2. These vectors are referred to as interrupt number, ISR number.
      3. ISR, Interrupt Service Routine
         1. Refer to the function when an interrupt is invoked.
      4. Devices interrupts often have a secondary layer of numbering, which numbers the interrupts according to the interrupt controller. __IRQ__.
      5. IRQ, interrupt Request.
         1. An interrupt request number is mapped to an actual __ISR__ number to the processor.
         2. There are usually of the order of 16 __IRQs__ and 256 __ISRs__.
         3. Internal interrupt are usually fixed __ISR__ number, but __IQR__ can be remapped.
         4. In x86 processor, __IRQ0__ could be mapped to __ISR32__.
   4. Generally software design is organized into 3 parts.
      1. Interrupt manager
         1. Register handler with hardware for __ISR__
         2. Handle mapping __IRQ__ to __ISR__.
      2. Interrupt handler themselves.
         1. Often each method are used for each exception
         2. For device interrupt will go through a single function, which will use one or more list to call registered functions.
      3. Handler for each interrupt
         1. For devices interrupt, always in driver, will register themselves in handler list.
         2. For software and exception, no need to have to be.
      4. Since interrupt can occurs at any time, the interrupt manager must make sure all updates to the hardware configuration be disabled, atomic operation need.

#####Spurious Interrupt
1. One phenomenon that often catches developers out is spurious interrupts These are also known as ghost interrupts because they do not originate from a device, the processor or software.
2. The most likely cause of such an interrupt is electrical interference causing the interrupt line to appear to signal an interrupt when it hasn't.
 
##### Device interrupt
1. Device interrupts require device specific handling.
2. Device interrupts are usually grouped by type. That is to say, all devices of a given category will trigger the same __IRQ__ number and thus the same interrupt on the processor.
3. Device interrupt numbers are often programmable and can be found by inspecting the device's configuration at runtime.
  
##### Exception
1. Exception interrupts fall into three categories:
   1. Expected, page fault.
   2. Unexpected but recoverable, 
   3. Unexpected and irrecoverable
 
##### System call
1. System calls are the most frequent use of software interrupt
2. They are the primary way for a program to make calls to the kernel. They are normally triggered by using a special interrupt instruction, __int 3__.
3. These are usually called interrupt gates because programs run in privilege ring 3.
4. A system call works by the program putting arguments into registers and then issuing the interrupt instruction
5. The interrupt instruction will also specify which interrupt number to invoke. This number is kernel-specific and decided by whoever developed the kernel.
6. On Linux the interrupt number (vector) on x86 and x64 systems is 0x80 (128). On Windows the vector is 0x2E (46).
 
##### Interrupt handler
1. Not attempt to allocate memory.
2. Must be programmed to be thread-safe
3. Since some interrupts require more complex processing which will require allocating memory, there has to be a method of handling interrupts that won't block programs. This technique is called deferred interrupts.

##### IRQs, Interrupt Request
1. __IRQs__ are methods (/routines) which execute when an interrupt from a device occurs
2. __IRQs__ are usually mapped to a fixed or programmable set of __ISRs__, in one contiguous block
3. Thus __IRQ__ numbers do not match the __ISR__ numbers which actually handle them
4. __IRQs__ can be disabled. In other words, the request can be ignored if the kernel does not want to know about it.
5. In general, a single __IRQ__ is allocated to one or more types of device
6. __IRQs__ are normally configured via the external controller chip (on x86, the PIC-Programmable Interrupt Controller).
7. Also, all __IRQs__ may go to a single __ISR__
8. IRQs are generally configured in the early stages of OS initialization.
9. When an __IRQ__ occurs, it is usually necessary for kernel to inform the interrupt controller:
   1. The __IRQ__ has been handled prior to return from the __IRQ__ interrupt handler, result in:
      1. Either no further __IRQs__ will be sent to the processor so no more interrupts will occur, until the interrupt controller is reset or informed the correct __IRQ__ has completed.
      2. Or, the __IRQ__ will immediately reoccur every time the kernel attempts to return from the interrupt.
   2. A single __IRQ__ occurs once and then all __IRQ__ are blocked.

##### Hardware interrupt line
1. A processor generally only has one physical interrupt line, so need interrupt controller.
2. Interrupt controllers come in many variations, since they are all board specific.
3. X86 programmable Interrupt Controller, __PIC__
   1. __PIC__ on x86 is a complex piece of hardware, allows the kernel to enable or disable all __IRQs__, as well as map __IRQs__ to any __ISRs__ within two set of 8 interrupt vectors.
   2. X86 __PIC__ has 16 __IRQs__, actually consists of two separate interrupt controllers which are chained as a master and a slave device.
      1. Master __PIC__ actually signals an interrupt to processor
      2. __IRQ__ 2 is reserved and used by the slave PIC.
      3. When the slave PIC receives an interrupt request and wishes to pass it on, it makes an interrupt request to the master __PIC__.
      4. The master and slaves __PICs__ also queue (/buffer) interrupts. When processing of one completes, the __PIC__ selects the next highest priority __IRQ__ on the queue.
   3. By default, BIOS maps __IRQs__ to __ISR__ as following:

          ISR |        Assignment
   -----------|--------------------------
       0 - 31 | Protected-Mode Exception
       8 - 15 | IRQs 0 - 7
    112 - 120 | IRQs 8 - 15
       Others | Free

   4. Most kernel remap this as following:
 
          ISR |        Assignment
   -----------|--------------------------
       0 - 31 | Protected-Mode Exception
      32 - 39 | IRQs 0 - 7
      40 - 47 | IRQs 8 - 15
       Others | Free

    5. And PIC can be accessed using following IO port
 
         Port |       Description
   -----------|--------------------------------
         0x20 | Control port of the master PIC
         0x21 | Data port of the master PIC
         0xa0 | Control port of the slave PIC
         0xa1 | Data port of the slave PIC
     
    6. X86 IRQ setup
       1. Disable maskable interrupts (__IRQs__) using __cli__
       2. Configuration of interrupt __ISR__) handlers
       3. PIC remap
       4. (Can be done at a later stage) Enable/disable required __IRQs__
       5. Enable maskable interrupts __IRQs__) using __sti__

    7. __IRQ__ list

          IRQ | Priority | Use
   -----------|----------|-----------------------------------------------------
           0  |     0    | Programmable Interval Timer
           1  |     1    | Keyboard (PS2)
           2  |     2    | Cascade / Internal
           3  |    11    | Serial Port 1 (COM-1)
           4  |    12    | Serial Port 2 (COM-2)
           5  |    13    | Parallel Port 2 & 3 or Sound Card
           6  |    14    | Floppy Disk
           7  |    15    | Parallel Port 1, Printer or Secondary Sound Card
           8  |     3    | Real-Time clock (RTC)
           9  |     4    | ACPI on intel, Any on non-intel
          10  |     5    | Any, eg. PCI / SCSI / NIC devices
          11  |     6    | Any, eg. PCI / SCSI / NIC devices
          12  |     7    | Mouse (PS2)
          13  |     8    | FPU / Co-processor / Inter-processor
          14  |     9    | Primary ATA
          15  |    10    | Secondary ATA

#####Interrupt Services Routine
1. Referred to as __ISRs__, are the functions which executed when an interrupt occurs, platform sensitive.
   1. Can be for an exception interrupt or software interrupt
   2. Exceptions generally require some change of state in the program which was interrupted
   3. Three types
      1. Exception (also called a trap or fault)
      2. Device notification usually handled as an __IRQ__, please see the __IRQs__ article)
      3. Software interrupt (e.g system call) (also called a gate or trap gate)
2. Most software is structured to handle exceptions separately from system calls and __IRQs__
3. Kernel software often has separate methods for different exceptions and a single method for system calls (and possibly __IRQs__)
4. X86 __ISR__ setup
   1. In x86, ISR are configured by the __IDT__.
   2. ISR routines have to be written in raw assembly code.
  
-----------------------------
