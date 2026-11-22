+   7.5.3 Automatic Garbage Collection ........................ 339
+   7.5.4 Deferring and Recalling Events ...................... 341
+   7.6 Event Delivery Mechanisms in QF ....................... 343
+   7.6.1 Direct Event Posting ................................ 343
+   7.6.2 Publish-Subscribe Event Delivery .................... 344
+   7.7 Time Management ....................................... 351
+   7.7.1 Time Event Structure and Interface .................. 351
+   7.7.2 The System Clock Tick and the QF_tick() Function .... 354
+   7.7.3 Arming and Disarming a Time Event ................... 356
+   7.8 Native QF Event Queue ................................. 359
+   7.8.1 The QEQueue Structure ............................... 360
+   7.8.2 Initialization of QEQueue ........................... 362
+   7.8.3 The Native QF Active Object Queue ................... 362
+   7.8.4 The "Raw" Thread-Safe Queue ......................... 367
+   7.9 Native QF Memory Pool ................................. 369
+   7.9.1 Initialization of the Native QF Memory Pool ......... 372
+   7.9.2 Obtaining a Memory Block from the Pool .............. 375
+   7.9.3 Recycling a Memory Block Back to the Pool ........... 376
+   7.10 Native QF Priority Set ............................... 377
+   7.11 Native Cooperative "Vanilla" Kernel .................. 379
+   7.11.1 The qvanilla.c Source File ......................... 380
+   7.11.2 The qvanilla.h Header File ......................... 384
+   7.12 QF Reference Manual .................................. 386
+   7.13 Summary .............................................. 387

# Chapter 8: Porting and Configuring QF ........................ 389

+   8.1 The QP Platform Abstraction Layer ...................... 390
+   8.1.1 Building QP Applications ........................... 390
+   8.1.2 Building QP Libraries .............................. 391
+   8.1.3 Directories and Files .............................. 392
+   8.1.4 The qep_port.h Header File ......................... 398
+   8.1.5 The qf_port.h Header File .......................... 400
+   Types of Platform-Specific QActive Data Members ............ 402
+   Base Class for Derivation of QActive ....................... 402
+   The Maximum Number of Active Objects in the Application .... 403
+   Various Object Sizes Within the QF Framework ............... 403
+   QF Critical Section Mechanism ............................ 404
+   Include Files Used by this QF Port ....................... 404
+   Interface Used Only Inside QF, But Not in Applications ..... 405
+   Active Object Event Queue Operations ..................... 406
+   QF Event Pool Operations ................................. 406
+   8.1.6 The qf_port.c Source File .......................... 407
+   8.1.7 The qf_port.h Header File .......................... 411