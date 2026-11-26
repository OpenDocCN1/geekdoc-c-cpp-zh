![](bbox=[0.18, 0.01, 0.82, 0.3])

# Figure 4.12. Bin with single free chunk

# Example 4.15. The frontlink code segment

Click here to view code image

```
01 BK = bin;
02 FD = BK->fd;
03 if (FD != BK) {
04 while (FD->fd != BK && S < chunksize(FD)) {
05 FD = FD->fd;
06 }
07 BK = FD->bk;
08 }
09 P->bk = BK;
10 P->fd = FD;
11 FD->bk = BK->fd = P;
```

When a chunk of memory is freed, it must be linked into the appropriate double-linked list. In some versions of dlmalloc, this is performed by the frontlink code segment. The frontlink code segment is executed after adjacent chunks are consolidated. Chunks are stored in the double-linked list in descending size order.

The attacker supplies the address of a memory chunk and arranges for the first 4 bytes of this memory chunk to contain executable code (that is, a jump instruction to shellcode). This is accomplished by writing these instructions into the last 4 bytes of the previous chunk in memory. (Remember that, as shown in Figure 4.3, the last 4 bytes of data in the previous chunk (if allocated) overlap with the current chunk).

After the frontlink code segment executes, the bin's forward and backward pointers reference the freed chunk, and the chunk's forward and backward pointers reference the bin. This is the expected behavior, as we now have a double-linked list containing the free chunk.

However, if the memory chunk referenced by P is freed a second time, the data structure is corrupted. As shown in Figure 4.13, the bin's forward and backward pointers still reference the chunk, but the chunk's forward and backward pointers become self-referential.