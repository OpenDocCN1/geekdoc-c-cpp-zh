# What You'll Learn in This Hour

+   - Exploring the Grand Central Dispatch mechanism with blocks
+   - Using a queue
+   - Using a concurrent queue

# Getting Started with Concurrency

Concurrency refers to the ability of a computer to run more than one task at the same time. Because all processor operations are carried out by the computer's processor, the capabilities of the processor come into play with concurrency.

> **NOTE**
> 
> **Running Multiple Tasks at the Same Time—What It Doesn't Mean**
> 
> When talking about concurrency, people are referring to processor tasks. A program can send a request to a printer to print a page, and the computer can continue processing other tasks while the printer chugs away. The computer can further send a request to a disk drive to read or write some data, and that operation can proceed without concurrency; printers and disk drives frequently chug away at the same time. The processor is normally only involved with sending an instruction to print or an instruction to read or write. The peripheral devices receive the instruction and then carry on their own processing. Computers actually have a number of separate processors, including processors to control communications. This discussion is in regard to the central processor.

# Looking at Processors Inside Computers

Many people refer to the computer and its processor synonymously. One computer has one processor, and that is the end of the story—at least until the advent of multicore chips. Each core on a chip is its own processor, and the chip contains management software that often allows each core to access shared data. (Note that this is a high-level conceptual overview.)