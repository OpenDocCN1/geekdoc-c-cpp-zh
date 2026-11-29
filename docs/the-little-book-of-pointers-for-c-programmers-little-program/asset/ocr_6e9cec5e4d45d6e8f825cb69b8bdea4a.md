# ## Field Order in a struct

Why did the program crash?
I didn't change anything significant, did I? I just tidied up the struct definition by re-ordering the fields.
It turns out that reordering the fields of a struct is a significant change. Because, strange as it may seem, my struct no longer takes up 24 bytes of memory. And when I allocate 24 bytes, I am not allocating the correct amount. Look, I run this code again:

```
```c
printf("size of MYSTRUCT = %d\n", sizeof(MYSTRUCT));
```
```

This is what I see:

```
```
size of MYSTRUCT = 32
```
```

# ## sizeof to the Rescue

This is why you should always use sizeof to calculate the actual size of a piece of data rather than assuming you know its size.
Let me delete this line of code:

```
```c
p = (MYSTRUCT*)calloc(COUNT, 24);
```
```

And I replace it with this:

```
```c
p = (MYSTRUCT*)calloc(COUNT, sizeof(MYSTRUCT));
```
```

And now when I run or debug the program my code works. I get no error message. And, what's even better, this time I can be confident that I have allocated the right amount of memory even if I, or someone else, decides to reorder the fields of my struct, or even add new fields to it. Because no matter what the size of the struct may be, sizeof returns the correct value when memory needs to be allocated.