OS_PRIO.C contains the code to set, clear, and search the bitmap table. These functions are internal to µC/OS-III and are placed in OS_PRIO.C to allow them to be optimized in assembly language by replacing OS_PRIO.C with an assembly language equivalent OS_PRIO.ASM, when necessary.

| Function | Description |
| :--- | :--- |
| OS_PrioGetHighest() | Find the highest priority level |
| OS_PrioInsert() | Set bit corresponding to priority level in the bitmap table |
| OS_PrioRemove() | Clear bit corresponding to priority level in the bitmap table |

Table 6-1 Priority Level access functions

To determine the highest priority level that contains ready-to-run tasks, the bitmap table is scanned until the first bit set in the lowest bit position is found using OS_PrioGetHighest(). The code for this function is shown in Listing 6-1.

```
OS_PRIO OS_PrioGetHighest (void)
{
    CPU_DATA *p_tbl;
    OS_PRIO prio;

    prio = OS_PRIO_BIT0;
    p_tbl = &OSPrioTbl[0];
    while (*p_tbl == (CPU_DATA)0) {      (1)
        prio += sizeof(CPU_DATA) * 8u;   (2)
        p_tbl++;
    }
    prio += (OS_PRIO)CPU_CntLeadZeros(*p_tbl);   (3)
    return (prio);
}
```

Listing 6-1 Finding the highest priority level

Ló-1(1) OS_PrioGetHighest() scans the table from OSPrioTbl[] until a non-zero entry is found. The loop will always terminate because there will always be a non-zero entry in the table because of the idle task.