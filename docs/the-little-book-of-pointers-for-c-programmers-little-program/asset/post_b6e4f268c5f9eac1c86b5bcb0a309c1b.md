
## realloc

Sometimes you may want to change the size of a block of allocated memory. To do that you can use realloc(). For example, I have allocated enough memory to hold the string "hello". That's six bytes, as calculated by sizeof: the 5 visible characters plus the null character terminator:

```c
char *s;
int i;

i = sizeof("hello");
s = (char*)malloc(1);
strncpy(s, "hello", 1);
printf("s is %s\n", s);
```

But now I decide I want to display the longer string "hello world". What do I do? Just concatenate "world" onto the end of the existing string like this?

```c
strcat(s, " world");
```

No! If I do that I am heading towards disaster. My program will, at best, malfunction (it will display 'junk' characters) and, at worst, it may even crash.

This is the error message that Microsoft C shows when I try to debug this program:

![](img/5da56a5669fd4a8f8500f652890826b3_55_0.png)

That's because I have only allocated enough memory for the string "hello". But I've tried to copy a larger string into that memory. And, quite simply, insufficient memory has been set aside to hold this larger string. That won't work. I have to allocate memory first.

Let's see how to do that. The string "hello world" contains twelve characters: 5 in "hello", 1 for the space, 5 for "world" and 1 for the null string terminator. So I need to allocate twelve bytes of memory.

I can do that by calling realloc() with the pointer to the previously allocated block of memory, which here is the char pointer s, as the first argument; and the new size in bytes, here 12, as the second argument:

```c
s = (char*)realloc(s, 12);
```

Now it is safe to store the longer string. All I need to do is concatenate the new string ("world") since realloc() will copy any existing data ("hello") into the new memory area:

```c
strcat(s, " world");
```

## 5 – Pointer Arithmetic

In some of the short programs we've looked at in this book, I've iterated over the items in an array just by adding 1 to the pointer variable. What happens when I do that?

### What is Pointer Arithmetic?

Here's an example, taken from the *MultipleIndirection* program in Chapter 3. I add 1 to pi, a pointer to an integer, in order to move to the next element in an array of integers:

```c
pi += 1;
```

But wait a minute, since the value of a pointer is a number that represents an address in memory, why does adding 1 to a pointer have the effect of moving it to the next element in an array?

Maybe it's because it just increases the value by one byte so it moves the pointer one byte in memory and that's where the next element in the array is stored?

But no, that doesn't make sense either. I know that my C compiler needs 4 bytes for an integer. So it would seem that when I add 1 to my int pointer I actually cause it to move 4 bytes in memory to point to the next int in my array. This is an example of 'pointer arithmetic' which is also sometimes called 'address arithmetic'.

### How big is an int?

In principle, an int could be stored in 2 bytes. In practice, most 32-bit or 64-bit C compilers store an int in 4-bytes. Other integer types may require varying numbers of bytes. For example a short typically requires 2 bytes and a long requires 4 bytes. If in doubt use the `sizeof` operator to return the size of a data-type.

To understand what is really going on here we need to look at how pointer arithmetic is done in C. Here, is my *AddressArithmetic1* sample program. In the version supplied in the code archive this program also includes numerous `printf()` statements and comments, which I've omitted from this listing for clarity:

### AddressArithmetic1

```c
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

#define COUNT 4

int main() {
    int *p;
    int a[COUNT];

    for (int i = 0; i < COUNT; i++) a[i] = i;

    p = a;
    p = p + 1;
    p = p + 2;
    p = p + 1;

    return 0;
}
```

In this program, I create an array of 4 integers. Since I have declared the array's size at the time of its declaration (shown below), memory will automatically be allocated for it on the stack so I don't need to call the `malloc()` function:

```c
int a[COUNT];
```

In the for loop I initialize the array with four integers from 0 to 3:

```c
for (int i = 0; i < COUNT; i++) a[i] = i;
```

I set the `p` pointer to point to it – that is, by assigning the array `a` to the pointer `p`, I set the *value* of `p` to the *address* of `a`:

```c
p = a;
```

This is now the situation. Pointer `p` points to the address of the array, `a`. The address of `a` is also the address where the first integer, `0`, is located. The diagram that follows shows this...

![](img/5da56a5669fd4a8f8500f652890826b3_60_0.png)

In the code of this project from the code archive, I have this `printf()` statement:

```c
printf("address of a is %p; value of p is %p [%d]; value pointed to by p\n", a, p, p, *p);
```

This is what is displayed:

```c
address of a is 0053FD88; value of p is 0053FD88 [5504392]; value pointed to by p is 0
```

This first shows the address of the array a, and the value of the pointer p. They are the same (**0053FD88** in hexadecimal or **5504392** in decimal), as you would expect.

Then I dereference p (that is, I print \*p as a decimal value) which shows me the integer to which p points. It is 0, the first element of the array. Then I add 1 to the pointer variable p:

```c
p = p + 1;
```

Once again, I print some information:

```c
address of a is 0053FD88; value of p is 0053FD8C [5504396]; value pointed to by p is 1
```

The pointer p now points to the second element, 1, in the array:

![](img/5da56a5669fd4a8f8500f652890826b3_60_1.png)

The address of the array never changes so this is the same number as before (0053FD88). The value of the pointer p has changed, however. Before I added 1 to it, the value was 0053FD88 in hexadecimal, which is the same as 5504392 in decimal. But now its value is 0053FD8C which is 5504396 in decimal.

### Decimal pointer values?

As I mentioned earlier, by tradition, pointer values in C are shown in hexadecimal. I've also used decimal format here (even though it's possible that your compiler may object) because, unless you are very familiar with hexadecimal numbers, decimals make it much easier to understand exactly what is going on.

Adding 1 to p has increased its value by 4. That's 4 bytes. Which is the size of an integer? As p is pointing to an array of integers it is now pointing to a location 4-bytes from the start of the array. When I dereference p I see that it points to the second element of the array, the integer 1.

### Incrementing Pointers

Why does adding 1 to the pointer p increase its value by 4? It's because C knows that the array a to which p points contains integers. That's how I declared it.

```c
int *p;
int a[COUNT];

for (int i = 0; i < COUNT; i++) a[i] = i;
p = a;
```

It knows that an int takes up 4 bytes and so it also knows that when I add 1 to my pointer, what I mean to do is to increase the value of that pointer (that is, to increment the address that it stores) by however many bytes are required in order to move to the next element of the array. In this case, since the array stores integers, it must move one integer's size through memory to get to the next integer in the array.

Now I add another 2 to the pointer:

```c
p = p + 2;
```

Remember, I previously added 1 to p. So when I add another 2, the original value of p has been increased by 3. That's 3 * 4 since 4 is the size of an int.

I print out the same range of information as before:

```c
address of a is 0053FD88; value of p is 0053FD94 [5504404]; value pointed to by p
is 3
```

I can see that the value of p – the address to which it points – has been increased (as expected) by 8; that is, twice the size of an int.

It was previously pointing to the first element in the array. Now it points to the fourth element (two more int’s worth of memory), which is the integer 3.

| address | 5504392 | 5504396 | 5504400 | 5504404 |
|---|---|---|---|---|
| int | 0 | 1 | 2 | 3 |
| offset | 0 | 4 | 8 | 12 |

![](img/5da56a5669fd4a8f8500f652890826b3_62_0.png)

Finally, I decide to see what will happen if I increment the pointer once again:

```c
p = p + 1;
```

It was already pointing to the final element in the array, so what will it point to now?

| address | 5504392 | 5504396 | 5504400 | 5504404 | 5504408 |
|---|---|---|---|---|---|
| int | 0 | 1 | 2 | 3 | ??????? |
| offset | 0 | 4 | 8 | 12 | |

![](img/5da56a5669fd4a8f8500f652890826b3_62_1.png)

The answer to that question is – well, your guess is as good as mine. This is what I see when I print the value stored at the address to which p now points:

```c
address of a is 0053FD88; value of p is 0053FD98 [5504408]; value pointed to by p
is -858993460
```
