
```c
for (int i = 0; i < LENGTH; i++) {
    printf("array address is %p\n", data);
    printf("item pointed to by pi is %d\n", *pi);
    printf("item pointed to by ppi is %p\n", "ppi");
    printf("item pointed to by double indirection of ppi is %d\n", **ppi);
    printf("The address of pi is %p and the value of ppi (what it points to) is %p\n", &pi, ppi);
    pi += 1;
}
```

At each turn through the loop, 1 is added to the pointer variable, pi:

```c
pi += 1;
```

Each time I add 1 to pi, you can think of pi as being advanced by one element – so that it points to the next element in the array:

![](img/5da56a5669fd4a8f8500f652890826b3_29_0.png)

This is a simple example of pointer arithmetic which will be explained later in this book. Now let’s look more closely at these printf() statements. The first printf() prints address of the data array. Here I have stuck to the convention of using the %p format specifier which prints an address as a hexadecimal value:

```c
printf("array address is %p\n", data);
```

The array address never changes, of course, so the same number is shown at each turn through the loop.

```text
array address is 009CA480
array address is 009CA480
array address is 009CA480
```

Next I dereference the int pointer pi, to display the integer (the actual data that is stored) at each index of the array:

```c
printf("item pointed to by pi is %d\n", *pi);
```

## One Level of Indirection

At the first turn through the loop, pi points to the start of the array so the first element, 0, is shown. In subsequent turns through the loop the other integers in the array, 1 and 2, are shown.

```text
item pointed to by pi is 0
item pointed to by pi is 1
item pointed to by pi is 2
```

## Two Levels of Indirection

Now I display the item pointed to by ppi:

```c
printf("item pointed to by ppi is %p\n", *ppi);
```

![](img/5da56a5669fd4a8f8500f652890826b3_30_0.png)

Recall that ppi is a pointer that points to another pointer pi. I assigned the data array to pi. At the *first turn* through the loop ppi is dereferenced to get the value stored at whatever it points to. It points to the pointer variable pi – and the value of pi is the address of the data array.

```text
array address is 009CA480
item pointed to by ppi is 009CA480
```

So we can see that ppi points to pi – and pi points to the data array. In order to go further and get the *value* pointed to by the pointer pi I need to use this double indirection operator, `**ppi`. This, in effect, says: *get the value of what is pointed to by the pointer that ppi points to.*

Here ppi points to the pointer pi; and pi points to an int. So `**ppi` gets the value of the int pointed to by pi.

## Many levels of indirection!

In C, you aren't restricted to just one or two levels of indirection. It is possible to have pointers to pointers to pointers if you really want to, like this:

```c
int ****ppi;
```

That might be useful in some cases but it would be confusing when learning to use pointers so we will stick to one or two levels of indirection.

## Iteration Using Pointer Arithmetic

At each turn through the loop `pi` is incremented to point to the next element of the array (`pi += 1`) and when I use double indirection `**ppi` returns the value pointed to by `pi` – that is, the next integer in the array.

This is my code:

```c
printf("item pointed to by ppi is %p\n", *ppi);
printf("item pointed to by double indirection of ppi is %d\n\n", **ppi);
```

And this is what is printed in the three turns through the loop:

```text
item pointed to by ppi is 009CA480
item pointed to by double indirection of ppi is 0

item pointed to by ppi is 009CA484
item pointed to by double indirection of ppi is 1

item pointed to by ppi is 009CA488
item pointed to by double indirection of ppi is 2
```

## Pointing to the Address of Another Pointer

I know this can be hard to follow so let’s look at this final printf() statement:

```c
printf("The address of pi is %p and the value of ppi (what it points to) \
is %p\n\n", &pi, ppi);
```

This displays the *address* of the pointer variable pi and the *value* of the pointer variable ppi.

```text
The address of pi is 00CFFA78 and the value of ppi (what it points to) is 00CFFA78
```

The two numbers are the same. And they *stay* the same at each turn through the loop. That shows that the value stored by the ppi variable is the *address* of the pi pointer variable. In this program, that address never changes.

| data | 0 | 1 | 2 |
|---|---|---|---|
| 009CA480 | 009CA480 | 009CA484 | 009CA488 |

![](img/5da56a5669fd4a8f8500f652890826b3_32_0.png)

In summary, *one level* of indirection `*ppi` gets the *value* of the pointer pi which here happens to be the address of the first integer (0) in the data array.

*Two levels* of indirection `**ppi` gets the element stored at the address that is pointed to by pi. In this program that is one of the integers in the data array: 0, 1 or 2. Each integer in the array has its own address, as shown in the preceding diagram.

The first element in the array (here the integer 0) has the same address as the array itself. Each subsequent element has an address which is at an ‘offset’ (a certain number of bytes of memory) from the start of the array. I’ll explain this in more detail when we look at pointer arithmetic later on.

## Still Confused?

Indirection can be hard to understand at first. Multiple indirection is even more difficult. You may need to use a debugger to step through the code in the MultipleIndirection sample project, one line at a time. It really is worth the effort. Once you understand this, you will have crossed one of the major barriers to understanding how pointers work.

## Multiple Indirection with Strings

Let's look at another example of multiple indirection – this time with an array of strings.

```c
#include <stdio.h>
#define LENGTH 3
char *words[LENGTH]; // some strings
int main(int argc, char **argv) {
    char *pc;
    char **ppc; // pointer to a pointer to a character
    printf("multiple indirection example\n");
    words[0] = "zero";
    words[1] = "one";
    words[2] = "two";
    for (int i = 0; i < LENGTH; i++) {
        printf("%s\n", words[i]);
    }
    ppc = words;
    for (int i = 0; i < LENGTH; i++) {
        ppc = words + i;
        pc = *ppc;
        while (*pc != 0) {
            printf("%c ", *pc);
            pc++;
        }
        printf("\n");
    }
    return 0;
}
```

Here I have a char pointer, pc, and a pointer-to-a-char-pointer, ppc. I have declared an array, words, to hold some strings.

### A String Pointer is a Pointer to Char

In C, a string is an array of characters terminated by the null character '\0' so I can declare a string as a pointer to a char – that is, a pointer to the address of the start of the array of characters in a string.

When I initialize a string or, as here, a string element in an array, C automatically appends a null character to that string:

```c
words[0] = "zero";
```

In this example, the string at index 0 of the words array contains these characters: 'z', 'e', 'r', 'o', '\0'.

So we now have an array named words containing three elements. Each element is itself an array of chars (the strings "zero", "one", "two"):

| | | | | | |
|---|---|---|---|---|---|
| words[0] | 'z' | 'e' | 'r' | 'o' | '\0' |
| words[1] | 'o' | 'n' | 'e' | '\0' | |
| words[2] | 't' | 'w' | 'o' | '\0' | |

This code assigns to my ppc variable, the address of the words array:

```c
ppc = words;
```

In a for loop I iterate through the array of strings and in the while loop (which is inside the for loop), I iterate through the characters in each string:

```c
for (int i = 0; i < LENGTH; i++) {
    ppc = words + i;
    pc = *ppc;
    while (*pc != 0) {
        printf("%c ", *pc);
        pc += 1;
    }
    printf("\n");
}
```

The code in the while loop prints the characters one by one, with a space between each character. On the first turn through the for loop, this is displayed:

```text
z e r o
```
