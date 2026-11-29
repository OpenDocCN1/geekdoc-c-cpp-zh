# Table 9.2 KMDF Samples by Device Usage Model

| Device Usage Model | Device or Driver Type | KMDF Sample |
|---|---|---|
| Hardware that supports only port-mapped I/O | Parallel port, legacy joystick port, and ISA devices | AMCC5933 ISA sample (S50933DK1) |
| Driver that handles I/O operations serially and reads or writes one port at a time | | |
| Driver that polls read operation at regular intervals from either a deferred procedure call (DPC) or a dedicated kernel thread | | |
| Hardware that supports port-mapped I/O and interrupts to notify the driver about input data and other asynchronous events | Serial port, parallel port, IDE controller, and PS/2 controller | Serial |
| Same as previous, but also supports memory-mapped I/O | Typical PCI and EISA devices for data acquisition that use direct memory access (DMA) | PLX9x5x |
| Same as previous, but also supports bus master DMA channels to read and write | Network adapters and similar PCI drivers | PCIDRV |
| Hardware that has more than one function or emulates more than one device | Multifunction PCI devices that do not conform to the PCI specification, multiport serial cards, and multiport network cards | Toaster bus driver |
| Driver that supports a virtual bus | Serial cards, and multiport network cards | |