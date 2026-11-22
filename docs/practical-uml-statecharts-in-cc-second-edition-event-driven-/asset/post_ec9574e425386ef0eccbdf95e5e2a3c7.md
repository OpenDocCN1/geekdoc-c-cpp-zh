
- 6.5.7 Memory Pools ....................................................................................289
- 6.6 Time Management ....................................................................................291
- 6.6.1 Time Events ........................................................................................291
- 6.6.2 System Clock Tick ..............................................................................293
- 6.7 Error and Exception Handling ....................................................................294
- 6.7.1 Design by Contract ................................................................................294
- 6.7.2 Errors versus Exceptional Conditions ....................................................296
- 6.7.3 Customizable Assertions in C and C++ ....................................................297
- 6.7.4 State-Based Handling of Exceptional Conditions ......................................300
- 6.7.5 Shipping with Assertions ........................................................................301
- 6.7.6 Asserting Guaranteed Event Delivery ......................................................302
- 6.8 Framework-Based Software Tracing ............................................................303
- 6.9 Summary ..................................................................................................304

## Chapter 7: Real-Time Framework Implementation ............................................307

- 7.1 Key Features of the QF Real-Time Framework ..............................................308
- 7.1.1 Source Code ..........................................................................................309
- 7.1.2 Portability ............................................................................................309
- 7.1.3 Scalability ............................................................................................310
- 7.1.4 Support for Modern State Machines ........................................................312
- 7.1.5 Direct Event Posting and Publish-Subscribe Event Delivery ......................312
- 7.1.6 Zero-Copy Event Memory Management ......................................................312
- 7.1.7 Open-Ended Number of Time Events ........................................................312
- 7.1.8 Native Event Queues ..............................................................................313
- 7.1.9 Native Memory Pool ...............................................................................313
- 7.1.10 Built-in "Vanilla" Scheduler ..................................................................313
- 7.1.11 Tight Integration with the QK Preemptive Kernel ....................................313
- 7.1.12 Low-Power Architecture ........................................................................313
- 7.1.13 Assertion-Based Error Handling ..............................................................314
- 7.1.14 Built-in Software Tracing Instrumentation ................................................314
- 7.2 QF Structure ...............................................................................................315
- 7.2.1 QF Source Code Organization ....................................................................316
- 7.3 Critical Sections in QF ................................................................................318
- 7.3.1 Saving and Restoring the Interrupt Status ................................................319
- 7.3.2 Unconditional Locking and Unlocking Interrupts ........................................321
- 7.3.3 Internal QF Macros for Interrupt Locking/Unlocking ...................................323
- 7.4 Active Objects .............................................................................................324
- 7.4.1 Internal State Machine of an Active Object ................................................328
- 7.4.2 Event Queue of an Active Object ................................................................328
- 7.4.3 Thread of Execution and Active Object Priority ...........................................330
- 7.5 Event Management in QF ..............................................................................333
- 7.5.1 Event Structure ........................................................................................333
- 7.5.2 Dynamic Event Allocation .........................................................................335

- 7.5.3 Automatic Garbage Collection ........................ 339
- 7.5.4 Deferring and Recalling Events ...................... 341
- 7.6 Event Delivery Mechanisms in QF ....................... 343
- 7.6.1 Direct Event Posting ................................ 343
- 7.6.2 Publish-Subscribe Event Delivery .................... 344
- 7.7 Time Management ....................................... 351
- 7.7.1 Time Event Structure and Interface .................. 351
- 7.7.2 The System Clock Tick and the QF_tick() Function .... 354
- 7.7.3 Arming and Disarming a Time Event ................... 356
- 7.8 Native QF Event Queue ................................. 359
- 7.8.1 The QEQueue Structure ............................... 360
- 7.8.2 Initialization of QEQueue ........................... 362
- 7.8.3 The Native QF Active Object Queue ................... 362
- 7.8.4 The "Raw" Thread-Safe Queue ......................... 367
- 7.9 Native QF Memory Pool ................................. 369
- 7.9.1 Initialization of the Native QF Memory Pool ......... 372
- 7.9.2 Obtaining a Memory Block from the Pool .............. 375
- 7.9.3 Recycling a Memory Block Back to the Pool ........... 376
- 7.10 Native QF Priority Set ............................... 377
- 7.11 Native Cooperative "Vanilla" Kernel .................. 379
- 7.11.1 The qvanilla.c Source File ......................... 380
- 7.11.2 The qvanilla.h Header File ......................... 384
- 7.12 QF Reference Manual .................................. 386
- 7.13 Summary .............................................. 387

## Chapter 8: Porting and Configuring QF ........................ 389

- 8.1 The QP Platform Abstraction Layer ...................... 390
- 8.1.1 Building QP Applications ........................... 390
- 8.1.2 Building QP Libraries .............................. 391
- 8.1.3 Directories and Files .............................. 392
- 8.1.4 The qep_port.h Header File ......................... 398
- 8.1.5 The qf_port.h Header File .......................... 400
- Types of Platform-Specific QActive Data Members ............ 402
- Base Class for Derivation of QActive ....................... 402
- The Maximum Number of Active Objects in the Application .... 403
- Various Object Sizes Within the QF Framework ............... 403
- QF Critical Section Mechanism ............................ 404
- Include Files Used by this QF Port ....................... 404
- Interface Used Only Inside QF, But Not in Applications ..... 405
- Active Object Event Queue Operations ..................... 406
- QF Event Pool Operations ................................. 406
- 8.1.6 The qf_port.c Source File .......................... 407
- 8.1.7 The qf_port.h Header File .......................... 411

## Table of Contents

- 8.1.8 Platform-Specific QF Callback Functions ........................ 412
- 8.1.9 System Clock Tick (Calling QF_tick()) ........................ 413
- 8.1.10 Building the QF Library .................................... 413
- 8.2 Porting the Cooperative "Vanilla" Kernel ...................... 414
- 8.2.1 The qep_port.h Header File .................................. 414
- 8.2.2 The qf_port.h Header File ................................... 415
- 8.2.3 The System Clock Tick (QF_tick()) ........................... 417
- 8.2.4 Idle Processing (QF_onIdle()) ............................... 418
- 8.3 QF Port to µC/OS-II (Conventional RTOS) ....................... 420
- 8.3.1 The qep_port.h Header File .................................. 422
- 8.3.2 The qf_port.h Header File ................................... 423
- 8.3.3 The qf_port.c Source File ................................... 425
- 8.3.4 Building the µC/OS-II Port .................................. 430
- 8.3.5 The System Clock Tick (QF_tick()) ........................... 430
- 8.3.6 Idle Processing ............................................. 431
- 8.4 QF Port to Linux (Conventional POSIX-Compliant OS) ............ 431
- 8.4.1 The qep_port.h Header File .................................. 432
- 8.4.2 The qf_port.h Header File ................................... 432
- 8.4.3 The qf_port.c Source File ................................... 435
- 8.5 Summary ....................................................... 441

## Chapter 9: Developing QP Application............................... 443

- 9.1 Guidelines for Developing QP Applications ..................... 444
- 9.1.1 Rules ....................................................... 444
- 9.1.2 Heuristics .................................................. 445
- 9.2 The Dining Philosopher Problem ................................ 446
- 9.2.1 Step 1: Requirements ........................................ 447
- 9.2.2 Step 2: Sequence Diagrams ................................... 447
- 9.2.3 Step 3: Signals, Events, and Active Objects ................. 449
- 9.2.4 Step 4: State Machines ...................................... 451
- 9.2.5 Step 5: Initializing and Starting the Application ........... 457
- 9.2.6 Step 6: Gracefully Terminating the Application .............. 460
- 9.3 Running DPP on Various Platforms .............................. 461
- 9.3.1 "Vanilla" Kernel on DOS ..................................... 461
- 9.3.2 "Vanilla" Kernel on Cortex-M3 ............................... 465
- 9.3.3 µC/OS-II .................................................... 469
- 9.3.4 Linux ....................................................... 472
- 9.4 Sizing Event Queues and Event Pools ........................... 476
- 9.4.1 In Sizing Event Queues ...................................... 477
- 9.4.2 Sizing Event Pools .......................................... 479
- 9.4.3 System Integration .......................................... 480
- 9.5 Summary ....................................................... 480
