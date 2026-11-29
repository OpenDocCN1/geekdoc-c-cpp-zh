
If you use complex data types, such as structs, the situation becomes even more error prone. The way structs are stored in memory is not predictable across different machine architectures. As I've shown here, even making an apparently trivial change to a struct, by reordering its fields, may change the amount of memory it needs.

![](img/5da56a5669fd4a8f8500f652890826b3_76_0.png)

## Alignment of memory

To a programmer, memory can appear as a simple array of bytes, starting at zero and ending at some very large number. But to the computer hardware, that's not how it looks at all. There are many factors involved to make this nice simple 'programmer' view work. It turns out that for speed, some data in this apparently simple array need to be aligned at 4, 8 or other powers of two. If you don't align things correctly, your program may well run more slowly or may not work at all.

## Structs and Pointer Arithmetic

In the last chapter we did pointer arithmetic with simple numeric data types. In fact, pointer arithmetic also works with more complicated types such as structs. This is how to do it.

### Calculate the Size of the Data type

Use the sizeof operator to calculate the amount of memory needed for a struct: `sizeof(MYSTRUCT)`

### Allocate Memory for an Array of struct

Define a pointer to a defined struct then allocate the correct amount of memory for a specific number of structs. Here I allocate enough memory for four MYSTRUCT structs:

```c
AddressArithmetic3
#define COUNT 4
MYSTRUCT *p, *q;
p = (MYSTRUCT*)calloc(COUNT, sizeof(MYSTRUCT));
```

### Do the Pointer Arithmetic

When you do pointer arithmetic you can let the compiler work out how many bytes are needed to go to the next element in an array. It doesn't matter whether the array contains integers, doubles, chars or structs, the pointer arithmetic works in exactly the same way.

If you have a pointer to an array of 4-byte integers and you add 1 to the pointer variable, the pointer will now reference the next element in the array – that is, the element 4 bytes along from the previous element.

If you have a pointer to an array of 24-byte structs and you add 1 to the pointer variable, this pointer will also reference the next element in the array – but this time it will be the element 24 bytes along from the previous element.

Here, for example, the pointer q adds 3 to the pointer p in order to reference the fourth struct in the array (recall the first struct is at index 0) to which p points:

```c
q = p;
q = p + 3;
```

### Don't Do Pointer Arithmetic with Generic Pointers

This sort of pointer arithmetic only works with arrays of specific data types. You can't do pointer arithmetic with generic pointers – pointers to void – unless they are first cast to a known type. Let's assume that I set the generic pointer v to point to the fourth element of the MYSTRUCT array to which p points:

```c
void *v;
v = p + 3;
```

I cannot now simply use v as a pointer to MYSTRUCT. I cannot index into the array like this: `v[3]`. And I can't do pointer arithmetic like this: `v = v + 3`. That's because the compiler doesn't know the actual data type to which v points.

So this works fine (because the compiler knows the pointer type of q):

```c
MYSTRUCT *p, *q;
q = p + 3;
printf("v->a %d\n", q->a);
```

### But this won't work:

```c
MYSTRUCT *p;
void *v;
v = p + 3;
printf("v->a %d\n", q->a);   // This is incorrect
```

This, however, will work (because I explicitly cast v to point to MYSTRUCT, so the compiler now knows (since I've told it, using the cast) what data type it is working with:

```c
printf("v->a %d\n", ((MYSTRUCT*)v)->a);
```

### Arrays of Structs May be Padded

Before we leave this subject, let's finally consider the implications of an array of structs in which the structs may not be completely 'filled' with data.

This would occur when some of the contiguous data fields contain data of different sizes as was the case in the version of MYSTRUCT that defined an int (4 bytes), followed by a double (8 bytes), then an int (4 bytes) then a long long int (8 bytes):

| A | A | A | A | \0 | \0 | \0 | \0 |
|---|---|---|---|---|---|---|---|
| B | B | B | B | B | B | B | B |
| C | C | C | C | \0 | \0 | \0 | \0 |
| D | D | D | D | D | D | D | D |

The memory between the 4-byte fields and the 8-byte fields that follow is unused. If I allocate memory using the `calloc()` function, this unused memory will be filled with zeros as shown above.

Let's consider how you might use pointer arithmetic to move through the memory used to store a struct in 4-byte increments. Here I'll use my generic pointer, v. I'll use this inside a for loop:

```c
for (int i = 0; i < sizeof(MYSTRUCT) / sizeof(int); i++) {
    printf("v[%d]=%d\n", i, ((int*)v)[i]);
}
```

At each turn through the loop I need to increment v by the size of MYSTRUCT divided by the size of an int. While I am going to use the sizeof operator to calculate these sizes (for reasons already explained), in order to help you understand what is happening here, I am going to assume that the size of MYSTRUCT is 32 bytes and the size of int is 4.

So this loop will run while i is less than 32/4: that is, 8. It will move through the data of a single MYSTRUCT struct in eight 4-byte chunks:

```c
for (int i = 0; i < sizeof(MYSTRUCT) / sizeof(int); i++)
```

I want to display an integer representation of the 4-bytes at each memory location. Remember, a generic pointer can't be used to do pointer arithmetic or array indexing. So this won't work:

```c
printf("v[%d]=%d\n", i, v[i]);      // Won't work!
```

But when I cast v as a pointer to int I will be able to use ordinary array indexing in order to get at an int-sized (4-byte) chunk of data, which is what I do in the for loop:

```c
printf("v[%d]=%d\n", i, ((int*)v)[i]);
```

Earlier in the program, I set the pointer v to point to the fourth element in the array (`v = p + 3`). The struct at that position has been initialized this data:

- a (int) = 3
- b (double) = 10000000003.000000
- c (int) = 60
- d (long long int) = 4294967299

And this is what the `printf()` in my for loop displays:

```
v[0]=3
v[1]=0
v[2]=538443776
v[3]=-1107468383
v[4]=60
v[5]=0
v[6]=3
v[7]=-1
```

We needn't be concerned by the values shown for indexes 2 and 3, or 6 and 7. In each case the data stored here requires 8 bytes, so displaying it in 4-byte chunks won't mean very much. What is more important is to notice the 'empty' chunk of memory that immediately follows each of the int data fields.

Consider the values displayed at these specific indexes:

```
v[0]=3
v[1]=0
v[4]=60
v[5]=0
```

The first int a takes up the first four bytes right at the start of the struct `v[0]`. This has the value 3.

Because the struct is aligned on 8-byte boundaries (to accommodate the 8-byte double and long long int fields), this leaves 4-bytes of unused memory between the int a and the double b that follows it.

Since I allocated memory with `calloc()` the unused memory has been filled with zeros. So when my loop displays the data at `v[1]`, it shows the value 0.

This zero is the 'padding' between field a and field b of the struct. You can see that the same padding occurs between the int field c (`v[4]`) and the long long int that follows it: that is why we find another 0 at index `v[5]`.

## In Summary

If you fail to obey the rules for data alignment, your program may run into problems. It might not run correctly or it may not produce the results that you expect. It may even crash completely. The important lesson to learn is that you should never make assumptions about data alignment. For example, you should not assume that a structure is of a predictable size. Instead, you should explicitly use sizeof to obtain the actual size. In that way, you can avoid unexpected problems before they occur.

# 7 – Lists and Data Structures

Arrays are convenient ways of storing lists of data items. In many cases, a simple array may be all you need whenever you want to create a linear list of items. But arrays have some disadvantages. The most obvious of these is that an array has a fixed length. If I declare an array for five elements I can’t add a sixth onto the end of it. Once an array has been created its size cannot be changed.

A workaround would be to create an array much bigger than I think I will ever need. So I might declare an array capable of storing 100 elements but only initialize it with 20. That gives me the option of adding another 80 elements if I happen to need them. But this is obviously inefficient and, in any case, my initial estimate might be wrong. I might need to add 81 new elements, in which case I have a problem.

One solution to this problem is to create a linked list instead of an array.

## Arrays and Linked lists

How is a linked list different from an array? Before discussing that, let’s first be sure that we understand exactly what array is.

### Arrays

Let’s suppose I have an array of five integers: 1, 2, 3, 4, 5. I could think of this as being a bit like a row of spreadsheet cells. Each cell represents a chunk of memory sufficient to hold a single element of a certain type. Here that would be four bytes of memory for each integer.

![](img/5da56a5669fd4a8f8500f652890826b3_82_0.png)

Before I add any elements to my array I have to allocate enough memory to hold a fixed number of data items. Each chunk of memory for each element of the array starts where the previous chunk of memory ends.
