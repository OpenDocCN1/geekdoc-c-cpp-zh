
## TABLE OF CONTENTS

- Emulator Use Cases ....................................119
- Advantages of Simulators and Emulators ................119
- Disadvantages of Simulators and Emulators .............120
- Summarizing Renode.....................................121
- References ............................................122

## Chapter 4: Zephyr RTOS Multithreading ....................123

- Kconfig ...............................................124
- Devicetrees and Devicetree Configuration ..............126
- Kconfig and Devicetree Usage Heuristics ...............127
- Multithreading in Zephyr...............................127
- Zephyr Kernel Mode and User Mode Threads ..............133
- An Overview of Generic Zephyr Features Pertaining to Privilege Modes, Stack Protection and Separation, User Mode Threads, and Memory Domains..134
- Privilege Modes .......................................134
- Safety Model and Threats That Zephyr RTOS Applications Need to Protect Against................................................135
- ARM Cortex M Memory Protection Unit (MPU): An Overview ............137
- User syscalls..........................................138
- Zephyr RTOS Thread Priorities .........................139
- Thread Custom Data ....................................141
- Dropping Privileges....................................141
- Thread Termination ....................................142
- System Threads ........................................142
- Basic Multithreading Scenarios ........................144
- Simple Multithreading Example .........................145
- FIFOs in Zephyr .......................................147
- Synchronizing Threads Using Semaphores and Sleeping................151
- Signalling Using a Condition Variable ....................................................157
- The Dining Philosophers Problem............................................................162
- Producers and Consumers and Multithreading...........................................170
- The Zephyr RTOS Producer-Consumer Example...........................................171
- Using Zephyr RTOS System Calls: Essential Concepts and Overview ............176
- Producer-Consumer Example Sample Driver Part .......................................179
- Shared Memory Partition, System Heap, Memory Pool, and Kernel Queues Part ....................................................185
- Application A Part....................................................................................186
- APP B Part............................................................................................194
- Shared Memory, Protected Memory Partitions, and Memory Domains .........200
- Memory Partitions....................................................................................200
- Zephyr Shared Memory Example ...............................................................205
- References..............................................................................................215

## Chapter 5: Message Queues, Pipes, Mailboxes, and Workqueues ....217

- Zephyr Message Queue .............................................................................218
- Message Queue – Technical Details and the Message Queue API...............219
- Overview of the Message Queue API Functions...........................................221
- Message Queue Example.............................................................................222
- Exercise Scenario Description .....................................................................223
- Zephyr Mailbox..........................................................................................236
- Mailbox Message Format.............................................................................237
- Mailbox Message Life Cycle........................................................................238
- Mailbox Sending and Receiving Thread Compatibility..............................238
- Mailbox Message Sending – Synchronous and Asynchronous ....................239
- The Mailbox API – Data Types and Functions..............................................239
- Message Descriptors ..................................................................................240

## TABLE OF CONTENTS

- Sending and Receiving Zephyr Mailbox Messages ....................242
- Sending a Message....................................................243
- Receiving a Mailbox Message........................................246
- Introductory Zephyr Mailbox Example ...............................251
- Zephyr RTOS Workqueues ............................................256
- Delayable Work ......................................................258
- Simple Workqueue Example 1 ........................................259
- Simple Workqueue Example 2 ........................................261
- Simple Workqueue Example 3 ........................................263
- Summary..............................................................267

## Chapter 6: Using Filesystems in Zephyr Applications .............269

- Quad-SPI (QSPI) .....................................................270
- SDC and MMC Cards ...................................................276
- SD Card Support via SPI..............................................277
- Zephyr RTOS Disk Access API .......................................278
- Zephyr File System API ..............................................279
- Working with Directories.............................................283
- File Systems – A High-Level Overview ..............................284
- Overview of the FAT File System and FatFs..........................285
- Overview of the LittleFS File System ..............................288
- Walkthrough of a LittleFS Example Program .........................288
- Summary..............................................................302
- References...........................................................302

## Chapter 7: Developing Zephyr BLE Applications ...................305

- BLE: A Short History ................................................306
- Uses of BLE .........................................................307
- BLE Architecture ....................................................307
- BLE Physical Layer .................................................................... 308
- BLE Link Layer .......................................................................... 309
- BLE Unicast Connection Scenario ................................................... 310
- BLE Broadcast Connect Scenario .................................................... 311
- BLE Link Layer Addressing ........................................................... 312
- BLE Packet Types ...................................................................... 312
- Connections and Connection Events ................................................. 313
- HCI (Host Controller Interface) Layer ........................................... 314
- Logical Link Control and Adaptation Protocol (L2CAP) Layer .................. 314
- BLE Actors – Peripherals, Broadcasters, Centrals, and Observers ............. 315
- BLE Peripheral ........................................................................ 315
- BLE Central ........................................................................... 315
- HCI – Generic Access Profile (GAP) .............................................. 316
- Attribute Protocol (ATT) ............................................................ 317
- Data Attributes ....................................................................... 317
- GATT Attribute and Data Hierarchy ............................................... 319
- Characteristics ....................................................................... 319
- Profiles .............................................................................. 320
- Attribute Operations .................................................................. 322
- Requests – Flow Control, Reading Attributes, and Writing to Attributes ...... 323
- Bluetooth 5 ............................................................................. 324
- BLE Security ............................................................................ 325
- Building and Testing Peripheral and Central BLE Applications ................ 327
- The nRF52840 Dongle and Its Uses .................................................. 327
- nRF Connect Bluetooth Low Energy Applications ................................. 328
- Setting Up an nRF52840 Dongle for Use with the nRF Connect for Desktop nRF BLE Application ...... 329
