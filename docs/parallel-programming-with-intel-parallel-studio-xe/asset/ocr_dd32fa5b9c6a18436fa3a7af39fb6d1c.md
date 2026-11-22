```
// printf( "%p, %p\n", &c[N*i+j], &a[N*i+k], &b[N*k+j] );
        }
    }
}
```

The right side of the Source view in Figure 12-9 shows the disassembly window (duplicated in Table 12-2). The instructions that take the most time are `addsdq` and `movsdq`.

# TABLE 12-2: The Assembly Lines

| ADDRESS | LINE | ASSEMBLY | CPU TIME |
|---|---|---|---|
| 0x400970 | 44 | cdqe | |
| 0x400972 | 44 | movsdq (%r11,%rax,8), %xmm0 | 0.002s |
| 0x400978 | 44 | mulsq (%r10,%rdx,8), %xmm0 | 0.309s |
| 0x40097e | 44 | addsdq (%rsi), %xmm0 | 5.314s |
| 0x400982 | 44 | movsdq %xmm0, (%rsi) | 1.323s |
| 0x400986 | 43 | jne 0x400960 <Block 16> | 0.298s |

Both of the `addsdq` and `movsdq` instructions access memory, so the underlying problem might be related to memory. If you are not an expert on assembler instructions, you can use the online context-sensitive help to display the instruction description, as shown in Figure 12-10.

![](bbox=[0.14, 0.59, 0.55, 0.67])

# FIGURE 12-10: Online instruction help

The code was built as a 64-bit application using GNU GCC version 4.1.2. If you have built a 32-bit application or used a different compiler, you may get different assembler instructions. The events that have been captured do not yet tell exactly what is happening in the CPU, although depending on your profiling experience you might be able to guess as to what the underlying cause is.

Try out a Lightweight Hotspots analysis for yourself using the instructions in Activity 12-2.