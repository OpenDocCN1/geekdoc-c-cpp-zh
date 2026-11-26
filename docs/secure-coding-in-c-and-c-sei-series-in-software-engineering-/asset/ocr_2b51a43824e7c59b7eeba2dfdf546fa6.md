global variables for each process. The PEB is referenced by each of the process thread environment blocks (TEBs), which in turn are referenced by the fs register. In Windows operating system versions before XP Service Pack 2, the PEB has a fixed address of 0x7FFDF000 for each process in the system. The only case in which the PEB is not located at the default address is when the system is configured to reserve 3GB for user-mode application instead of the default 2GB. The PEB structure is documented by the NTInternals.net team [Nowak 2004]. It is possible, using their definition for the PEB structure, to retrieve information about heap data structures, including the maximum number of heaps, the actual number of heaps, the location of the default heap, and a pointer to an array containing the locations of all the heaps. The relationships among these data structures are shown in Figure 4.15.

6. In XP Service Pack 2, the PEB location is no longer constant. The PEB stays close to the old address but may shift by a few pages.

![](bbox=[0.28, 0.18, 0.72, 0.33])

# Figure 4.15. Process environment block and heap structures

# Free Lists

Matt Conover [Conover 2004, 1999] and Oded Horovitz [Horovitz 2002] have documented many of the heap data structures relevant to a discussion of security issues using RtlHeap. The most important of these structures is an array of 128 double-linked lists located at an offset of 0x178 from the start of the heap (that is, the address returned by HeapCreate()). We refer to this array as FreeList[]. These lists are used by RtlHeap to keep track of free chunks.

FreeList[] is an array of LIST_ENTRY structures, where each LIST_ENTRY represents the head of a double-linked list. The LIST_ENTRY structure is defined in winnt.h and consists of a forward link (flink) and a backward link (blink). Each list manages free chunks of a particular size. The chunk size is equal to the table row index * 8 bytes. FreeList[0] is an exception, containing buffers greater than 1,024 bytes but smaller than the virtual allocation threshold.

Free chunks in this list are sorted from smallest to largest. Figure 4.16 shows the FreeList[] data structure at runtime. Currently, the heap associated with this data structure contains eight free chunks. Two of these chunks are 16 bytes in length and are maintained on the linked list stored at FreeList[2]. Two more chunks of 48 bytes each are maintained on the linked list at FreeList[6]. In both cases, you can see that the relationship between the size of the chunk and the location of the free list in the array is maintained. The final four free chunks of 1,400, 2,000, 2,000, and 2,408 bytes are all greater than 1,024 and are maintained on FreeList[0] in order of increasing size.

![](bbox=[0.15, 0.61, 0.85, 0.66])

![](bbox=[0.15, 0.68, 0.85, 0.9])

# Figure 4.16. FreeList data structure (Source: [Conover 2004])

When a new heap is created, the free lists are initially empty. (When a list is empty, the forward and backward links point to the list head.) This changes as soon as the first chunk of memory is allocated. Memory in the page that is not allocated as part of the first chunk or used for heap control structures is added to a free list. For relatively small allocations (less than 1,472