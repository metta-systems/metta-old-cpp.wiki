#### DWARF debug parser

DWARF parser can currently find basic function symbol info based on address, but more is needed: function arguments decoding, for example.

 * https://twiki.cern.ch/twiki/bin/view/Atlas/UsingPahole A library that uses DWARF debug info to analyze structures' alignment.

#### Mobile distributed computing

http://www.uplinq.com/pdf/TECH_Parallel_Computing_with_OpenCL_on_Qualcomm-based_Devices.pdf

#### ACPI

[ACPI Component Architecture](http://www.acpica.org/)

#### Development tasks

This is a bunch of largely unsorted things that I need to address at some point in time.
(@todo Move to TODO file in master)

  * PCI bus enumeration ([x] enumeration works, not optimal)
    * assigning PCI irqs and handlers
  * APIC
  * IO APIC
  * x2APIC
  * syscall/sysret, sysenter/sysexit in addition to current "int 99"
  * Device driver infra
  * [NE2k driver](http://git.tyndur.org/?p=cdi.git;a=tree;f=ne2k;h=b603aa3121820c8c37a508c9ed9dcafccdff1b1c;hb=HEAD)
  * SMP - may require serious redesign
  * NUMA-style CPU addressing
  * PC keyboard driver
  * USB bus
  * Simple [Bochs Graphics Adapter](http://wiki.osdev.org/BGA)
  * [Intel GMA driver](http://www.x.org/docs/intel/) :o
  * ARM port
  * Hosted port

To actually excercise what infra is needed at what levels, follow this simple way:
  * Scan pcibus
    * This needs access interface
  * Find netdev
  * Start netdev driver
    * needs irq assignment
    * needs irq handler installation
  * Send and receive packets
    * needs io fbufs
    * needs synchro events
    * needs client QoS
  * Use ipv6 packets
    * needs network stacking/layering

Another realistic scenario more on the HID side:
  * make a simple cli: type in an arcname and it will try to look it up and print out formatted according to the type
    * this needs events, contexts etc all running...
  * needs keyboard HID driver (PS2 or USB)
    * for USB a huge pile of protocol handling must be implemented

#### Security System ideas

 * No separate root user. An "admin" role instead which can be given to users who need to administrate computer.
Gaining admin capability is by running /applications/system/admin command, which will ask you for separate admin password (different for each user).

 * Такая возможность реализуется в виде мандата (capability), который включает не только указатель на порт, но и список прав, которыми другой процесс обладает по отношению к данному порту (например, право выполнить операцию ПОСЛАТЬ - SEND).


#### UI and Userspace ideas

**Edda** - enhanced debugger and disassembler.
Uses some techniques from IDA and similar to interactively and intellectually parse any chunks of code.
Advanced stack checking - you can detect what the values on the stack are most likely pointing to / representing by pressing a single button.
Graphical data structures relations representation.

----

Drag app window and drop to other box in Network Neighborhood to run it's UI there.

 * derives from BeOS-inspired app separation to server part and UI part - the server part stays on local box, while UI can migrate.
 * should be relatively easy to migrate server part as well.

----

Some ways to achieve userfriendly interface:
 * No text mode
 * Data persistence
 * Some navigational bits of Archie would be good to have from grounds up
 * Component based architecture, allowing constructing system out of blocks by choosing the ones you like more.
   * even connecting applications that would otherwise be command line utilies, using a graphical connection tool similar to CLAM makes it possible to create sophisticated and more flexible than unixish one-input - one-output command chaining. (a small toolbox icon on the main desktop, which opens this "tasklet" manager with a prepopulated set of ready-to-go tasklets)
