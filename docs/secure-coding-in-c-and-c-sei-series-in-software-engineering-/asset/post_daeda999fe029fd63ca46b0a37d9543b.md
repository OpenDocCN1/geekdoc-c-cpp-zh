
The unlink technique was first introduced by Solar Designer and successfully used against versions of Netscape browsers, traceroute, and slocate that used dlmalloc [Solar 2000].

The unlink technique is used to exploit a buffer overflow to manipulate the boundary tags on chunks of memory to trick the `unlink()` macro into writing 4 bytes of data to an arbitrary location. The program shown in Example 4.14, for instance, is vulnerable to a buffer overflow that can be exploited using this technique.

The vulnerable program allocates three chunks of memory (lines 5–7). The program accepts a single string argument that is copied into `first` (line 8). This unbounded `strcpy()` operation is susceptible to a buffer overflow. The boundary tag can be overwritten by a string argument exceeding the length of `first` because the boundary tag for `second` is located directly after the first buffer.

### Example 4.14. Code Vulnerable to an Exploit Using the Unlink Technique

Click here to view code image

```
01 #include <stdlib.h>
02 #include <string.h>
03 int main(int argc, char *argv[]) {
04     char *first, *second, *third;
05     first = malloc(666);
06     second = malloc(12);
07     third = malloc(12);
08     strcpy(first, argv[1]);
09     free(first);
10     free(second);
11     free(third);
12     return(0);
13 }
```

After copying the argument (and presumably performing some other processing), the program calls `free()` (line 9) to deallocate the first chunk of memory. Figure 4.6 shows the contents of the heap at the time `free()` is called for the first time.

![](img/306ff08bf9633cc820247ee762b7c9da_122_0.png)

### Figure 4.6. Heap contents at the first call to free()

If the second chunk is unallocated, the `free()` operation will attempt to consolidate it with the first chunk. To determine whether the second chunk is unallocated, `free()` checks the `PREV_INUSE` bit of the third chunk. The location of the third chunk is determined by adding the size of the second chunk to its starting address. During normal operations, the `PREV_INUSE` bit of the third chunk is set because the second chunk is still allocated, as shown in Figure 4.7.

![](img/306ff08bf9633cc820247ee762b7c9da_123_0.png)

### Figure 4.7. PREV_INUSE bit of the third chunk set

Consequently, the first and second chunks are not consolidated.

Because the vulnerable buffer is allocated on the heap, and not on the stack, the attacker cannot simply overwrite the return address to exploit the vulnerability and execute arbitrary code. The attacker can overwrite the boundary tag associated with the second chunk of memory, as shown in Figure 4.8, because this boundary tag is located immediately after the end of the first chunk. The size of the first chunk (672 bytes) is the result of the requested size of 666 bytes, plus 4 bytes for the size, rounded up to the next multiple of 8 bytes.

![](img/306ff08bf9633cc820247ee762b7c9da_123_1.png)

### Figure 4.8. Buffer overflow overwriting boundary tag

Figure 4.9 shows a malicious argument that can be used to overwrite the boundary tags for the second chunk. This argument overwrites the previous size field, size of chunk, and forward and backward pointers in the second chunk—altering the behavior of the call to free() (line 9). In particular, the size field in the second chunk is overwritten with the value –4 so that when free() attempts to determine the location of the third chunk by adding the size field to the starting address of the second chunk, it instead subtracts 4. Doug Lea’s malloc now mistakenly believes that the start of the next contiguous chunk is 4 bytes before the start of the second chunk.

![](img/306ff08bf9633cc820247ee762b7c9da_124_0.png)

### Figure 4.9. Malicious argument used in unlink technique

The malicious argument, of course, ensures that the location where dlmalloc finds the PREV_INUSE bit is clear, tricking dlmalloc into believing the second chunk is unallocated—so the free() operation invokes the unlink() macro to consolidate the two chunks.

Figure 4.10 shows the contents of the second chunk when the unlink() macro is called. The first line of unlink, FD = P->fd, assigns the value in P->fd (provided as part of the malicious argument) to FD. The second line of the unlink() macro, BK = P->bk, assigns the value of P->bk, also provided by the malicious argument to BK. The third line of the unlink() macro, FD->bk = BK, overwrites the address specified by FD + 12 (the offset of the bk field in the structure) with the value of bk. In other words, the unlink() macro writes 4 bytes of data supplied by an attacker to a 4-byte address also supplied by the attacker.

| First chunk | Size of foregoing chunk, if unallocated | |
| --- | --- | --- |
| | Size of chunk = 672 | P |
| | 664 bytes | |
| Second chunk | Fake size field | 0 |
| | Size of chunk = -4 | 0 |
| | fd | |
| | bk | |
| Third chunk | 4 bytes | |
| | Size of chunk, in bytes | 1 |
| | ... | |

### Figure 4.10. Memory in second chunk

Once an attacker can write 4 bytes of data to an arbitrary address, it becomes a relatively simple matter to execute arbitrary code with the permissions of the vulnerable program. An attacker could, for example, provide the address of the return pointer on the stack and use the unlink() macro to overwrite the address with the address of malicious code. Another possibility is to overwrite the address of a function called by the vulnerable program with the address of the malicious code. For example, an attacker can examine the executable image to find the address of the jump slot for the free() library call. This is possible with ELF binary format because the global offset table (GOT) is writable. The equivalent information cannot be overwritten when the Windows binary format is used.

The address -12 is included in the malicious argument so that the unlink() method overwrites the address of the free() library call with the address of the shellcode. The shellcode is then executed as a result of the call to free() (line 10 of the vulnerable program). The shellcode jumps over the first 12 bytes because some of this memory is overwritten by unlink() when making the assignment BK->fd = FD. The value BK->fd references the address of the shellcode plus 8; consequently, bytes 9 to 12 of the shellcode are overwritten.

Exploitation of a buffer overflow in the heap is not particularly difficult. The most difficult part of this exploit is determining the size of the first chunk so that the boundary tag for the second argument can be precisely overwritten. To do this, an attacker could copy and paste the request2size(req, nb) macro from dlmalloc into his or her exploit code and use this macro to calculate the size of the chunk.

## 4.7. Double-Free Vulnerabilities

Doug Lea's malloc is also susceptible to double-free vulnerabilities. This type of vulnerability arises from freeing the same chunk of memory twice without its being reallocated between the two free operations.

For a double-free exploit to be successful, two conditions must be met. The chunk to be freed must be isolated in memory (that is, the adjacent chunks must be allocated so that no consolidation takes place), and the bin into which the chunk is to be placed must be empty.

Figure 4.11 shows an empty bin and an allocated memory chunk. Because it is empty, the bin's forward and backward pointers are self-referential. There is no link between the bin and chunk because the chunk is allocated.

![](img/306ff08bf9633cc820247ee762b7c9da_125_0.png)

### Figure 4.11. Empty bin and allocated chunk

Figure 4.12 shows these data structures again after the memory chunk referenced by P is freed. The free() function adds the free chunk to the bin using the frontlink code segment shown in Example 4.15.

![](img/306ff08bf9633cc820247ee762b7c9da_126_0.png)

### Figure 4.12. Bin with single free chunk

### Example 4.15. The frontlink code segment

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
