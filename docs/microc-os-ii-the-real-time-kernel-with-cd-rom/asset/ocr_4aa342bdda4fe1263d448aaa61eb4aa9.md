```
Listing 12.7 OSMemQuery().

pdata->OSBlkSize = pmem->OSMemBlkSize;
pdata->OSNB1ks = pmem->OSMemNB1ks;
pdata->OSNFree = pmem->OSMemNFree;
OS_EXIT_CRITICAL();
pdata->OSNUsed = pdata->OSNBlks - pdata->OSNFree;
return (OS_NO_ERR);
}
```

+   L12.7(1) As usual, we start off by checking the arguments passed to the function.
+   L12.7(2) All the fields found in OS_MEM are copied to the OS_MEM_DATA data structure with interrupts disabled. This process ensures that the fields are not altered until they are all copied.
+   L12.7(3) You should also notice that computation of the number of blocks used is performed outside of the critical section because it's done using the local copy of the data.

# 12.05 Using Memory Partitions

Figure 12.5 shows an example of how you can use the dynamic memory allocation feature of µC/OS-II, as well as its message-passing capability (see Chapter 11, "Message Queue Management"). Also, refer to Listing 12.9 for the pseudocode of the two tasks shown. The numbers in parentheses in Figure 12.5 correspond to the appropriate action in Listing 12.9.

# Figure 12.5 Using dynamic memory allocation.

![](bbox=[0.15, 0.56, 0.78, 0.94])