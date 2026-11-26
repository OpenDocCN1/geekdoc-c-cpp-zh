The unlink technique was first introduced by Solar Designer and successfully used against versions of Netscape browsers, traceroute, and slocate that used dlmalloc [Solar 2000].

The unlink technique is used to exploit a buffer overflow to manipulate the boundary tags on chunks of memory to trick the `unlink()` macro into writing 4 bytes of data to an arbitrary location. The program shown in Example 4.14, for instance, is vulnerable to a buffer overflow that can be exploited using this technique.

The vulnerable program allocates three chunks of memory (lines 5–7). The program accepts a single string argument that is copied into `first` (line 8). This unbounded `strcpy()` operation is susceptible to a buffer overflow. The boundary tag can be overwritten by a string argument exceeding the length of `first` because the boundary tag for `second` is located directly after the first buffer.

# Example 4.14. Code Vulnerable to an Exploit Using the Unlink Technique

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

![](bbox=[0.35, 0.48, 0.7, 0.85])

# Figure 4.6. Heap contents at the first call to free()

If the second chunk is unallocated, the `free()` operation will attempt to consolidate it with the first chunk. To determine whether the second chunk is unallocated, `free()` checks the `PREV_INUSE` bit of the third chunk. The location of the third chunk is determined by adding the size of the second chunk to its starting address. During normal operations, the `PREV_INUSE` bit of the third chunk is set because the second chunk is still allocated, as shown in Figure 4.7.