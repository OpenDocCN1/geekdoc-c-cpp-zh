+   10.02 Waiting for a Message at a Mailbox, OSMboxPend() .... 235

+   10.03 Sending a Message to a Mailbox, OSMboxPost() .... 238

+   10.04 Sending a Message to a Mailbox, OSMboxPostOpt() .... 239

+   10.05 Getting a Message without Waiting (Non-blocking),
+   OSMboxAccept() .... 241

+   10.06 Obtaining the Status of a Mailbox, OSMboxQuery() .... 242

+   10.07 Using a Mailbox as a Binary Semaphore .... 244

+   10.08 Using a Mailbox Instead of OSTimeDly() .... 245

# Chapter 11 Message Queue Management .... 247

+   11.00 Creating a Message Queue, OSQCreate() .... 251

+   11.01 Deleting a Message Queue, OSQDel() .... 253

+   11.02 Waiting for a Message at a Queue (Blocking), OSQPend() .256

+   11.03 Sending a Message to a Queue (FIFO), OSQPost() .... 259

+   11.04 Sending a Message to a Queue (LIFO), OSQPostFront() 261

+   11.05 Sending a Message to a Queue (FIFO or LIFO),
+   OSQPostOpt() .... 262

+   11.06 Getting a Message Without Waiting, OSQAccept() .... 265

+   11.07 Flushing a Queue, OSQFlush() .... 267

+   11.08 Obtaining the Status of a Queue, OSQQuery() .... 268

+   11.09 Using a Message Queue When Reading Analog Inputs .... 270

+   11.10 Using a Queue as a Counting Semaphore .... 271

# Chapter 12 Memory Management .... 273

+   12.00 Memory Control Blocks .... 274

+   12.01 Creating a Partition, OSMemCreate() .... 276

+   12.02 Obtaining a Memory Block, OSMemGet() .... 279

+   12.03 Returning a Memory Block, OSMemPut() .... 280

+   12.04 Obtaining Status of a Memory Partition, OSMemQuery() .... 282

+   12.05 Using Memory Partitions .... 283

+   12.06 Waiting for Memory Blocks from a Partition .... 285

# Chapter 13 Porting µC/OS-II .... 287

+   13.00 Development Tools .... 289

+   13.01 Directories and Files .... 290

+   13.02 INCLUDES.H .... 291

+   13.03 OS_CPU.H .... 291

+   13.04 OS_CPU_C.C .... 297

+   13.05 OS_CPU_A.ASM .... 304

+   13.06 Testing a Port .... 310