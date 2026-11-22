# CHAPTER 16: PARALLELIZING LEGACY CODE 463

# Introducing the Dhrystone Benchmark 464

+   The Structure of the Code 464

+   Global and Shared Variables 464

# The Hands-On Projects 466

+   Building the Projects 466

+   Project Targets 466

+   An Example Build 467

+   Adding Amplifier XE APIs to Timestamp the Dhrystone Loop 468

+   Viewing the Results 469

# Parallelizing the C Version 472

+   Attempt One: Synchronizing Shared Variable Access 472

+   The Results 473

+   Is It Successful? 475

+   Attempt Two: Duplicating Global Variables 476

+   Initializing and Accessing the Global Variables 477

+   The Results 477

+   Is It Successful? 478

# Parallelizing the C++ Version 478

+   Attempt Three: Wrapping the Application in a C++ Class 479

+   Scheduling the Parallel Runs 480

+   Silencing the Output 480

+   The Results 481

+   Is It Successful? 482

+   Attempt Four: Using Cilk Plus Holders 482

+   Developing the Wrappers 483

+   The Results 486

+   Is It Successful? 486

# Overview of the Results 487

+   Performance 487

+   Editing Effort 488

# Summary 488

# INDEX 489