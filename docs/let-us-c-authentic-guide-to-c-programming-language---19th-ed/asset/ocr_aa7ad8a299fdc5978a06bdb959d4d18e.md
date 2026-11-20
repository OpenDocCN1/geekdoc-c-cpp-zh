Observe carefully, how **printf()** is used in **display3()** to print structure elements. We can't use **pb.name** or **pb.pages** because **pb** is not a structure variable but a pointer to a structure. In such cases C provides an operator **->** to refer to the structure elements. Remember that on the left-hand side of the **->** operator, there must always be a pointer to a structure.

# Packing Structure Elements

Consider the following code snippet:

```
struct emp
{
    int a ; char ch ; float s ;
} ;
struct emp e ;
printf ( "%u %u %u\n", &e.a, &e.ch, &e.s ) ;
```

If we execute this program using TC/TC++ Compiler we get the addresses as:

```
65518 65520 65521
```

As expected, in memory the **char** begins immediately after the **int** and **float** begins immediately after the **char**.

However, if we run the same program using Visual Studio compiler then the output turns out to be:

```
1245044 1245048 1245052
```

It can be observed from this output that the **float** doesn't get stored in the immediately next location after the **char**. In fact, there is a hole of three bytes after the **char**. Let us understand the reason for this.

Visual Studio is a 32-bit compiler targeted to generate code for a 32-bit microprocessor. The architecture of this microprocessor is such that it is able to fetch the data that is present at an address, which is a multiple of four much faster than the data present at any other address. Hence the compiler aligns every element of a structure at an address that is multiple of four. Hence the three holes between the **char** and the **float**.

However, some programs need to exercise precise control over the memory areas where data is placed. For example, suppose we wish to read the contents of the boot sector (first sector on the hard disk) into a