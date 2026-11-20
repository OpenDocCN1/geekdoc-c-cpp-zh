# # Answers

This section contains the answers to the lesson review questions and solutions to the case scenarios in this chapter.

# ## Lesson 1

1. Correct Answer: A

A. Correct: The System: Processor Queue Length indicates the number of processes at a machine level that are waiting for a processor to be allocated.

B. Incorrect: The System: Processor Queue Length includes all SQL Server requests that are waiting for processor resources to be allocated. The counter also includes requests from any other applications and the operating system that are waiting on processor resources.

C. Incorrect: You can derive the number of processors actively performing work by using the Processor: % Processor Time counter with all associated instances.

D. Incorrect: The amount of time a given processor is in use is retrieved from an instance of the Processor: % Processor Time counter.

2. Correct Answer: D

A. Incorrect: Free pages is the total number of pages on all free lists.

B. Incorrect: Page lookups/sec is the number of requests to find a page in the buffer pool.

C. Incorrect: Page reads/sec is the number of physical database page reads that are issued per second.

D. Correct: Page Life Expectancy is the number of seconds a page will stay in the buffer pool without references.

3. Correct Answer: A

A. Correct: Physical Disk: Avg. Disk Queue Length counter determines how many system requests, on average, are waiting for disk access.

B. Incorrect: PhysicalDisk: % Disk Time counter monitors the percentage of time that the disk is busy with read/write activity.

C. Incorrect: SQL Server: Buffer Manager: Page reads/sec is the number of physical database page reads that are issued per second.

D. Correct: SQL Server: Buffer Manager: Page writes/sec is the number of physical database page writes that are issued per second.