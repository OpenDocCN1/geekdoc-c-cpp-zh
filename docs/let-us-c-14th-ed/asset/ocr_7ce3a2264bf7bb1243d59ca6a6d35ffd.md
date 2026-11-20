Now we declare a similar data type, but instead of using a structure we use a union.

```
union a
{
    short int i;
    char ch[ 2 ];
};
union a key ;
```

Representation of this data type in memory is shown in Figure 22.2.

![](bbox=[0.215, 0.362, 0.78, 0.492])

# Figure 22.2

As shown in Figure 22.2, the union occupies only 2 bytes in memory. Note that the same memory locations that are used for key.i are also being used by key.ch[ 0 ] and key.ch[ 1 ]. It means that the memory locations being used by key.i can also be accessed using key.ch[ 0 ] and key.ch[ 1 ]. What purpose does this serve? Well, now we can access the 2 bytes simultaneously (by using key.i) or the same 2 bytes individually (using key.ch[ 0 ] and key.ch[ 1 ]).

This is a frequent requirement while interacting with the hardware, i.e., sometimes we are required to access 2 bytes simultaneously and sometimes each byte individually. Faced with such a situation, using union is the answer, usually.

Perhaps you would be able to understand the union data type more thoroughly if we take a fresh look at the output of the above program. Here it is...

```
key.i = 512
key.ch[ 0 ] = 0
key.ch[ 1 ] = 2
```