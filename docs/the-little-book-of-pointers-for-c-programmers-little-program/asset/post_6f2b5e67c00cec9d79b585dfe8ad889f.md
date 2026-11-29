

![](img/5da56a5669fd4a8f8500f652890826b3_22_0.png)

That is, in effect, what a pointer variable does. An array, just like a warehouse, occupies a physical location. A pointer variable, like the card, stores the address of that location.

### str1[] and *str2

In summary, look at the code in two printf() statements again and compare it with the output. You can see that &str1 and str1 are identical – they are both the address of the character array "Hello". But &str2 and str2 are different things. &str2 is the address of the pointer variable whereas str2 is the value of the pointer variable; and that value happens to be the address of the character array "Goodbye".

### Array Initialization

Look at this short example. In this case, I want both to declare and initialize an array:

```c
int p1[] = {1,2,3};
```

Compare the code above with code shown below:

```c
int *p2 = {1,2,3};
```

The first example will compile, while the second will not. Why is this?

The first example (int p1[]) declares p1 as an array – that's what the square brackets mean. So it can take an array initializer ({1,2,3}) – that's what the curly brackets do.

The second example (int *p2) declares p2 as a pointer and tries to initialize it with the address of the array initializer in curly brackets. C syntax does not allow this, so it fails.

## Visualizing Pointers and Arrays

To help clarify the relationship between an array, an address and a pointer, look at this diagram:

| Name | str1 |  |  |  |  |  |
|---|---|---|---|---|---|---|
| Data | 'H' | 'e' | 'l' | 'l' | 'o' | '\0' |
| Address | 7339688 |  |  |  |  |  |

| Data | 'G' | 'o' | 'o' | 'd' | 'b' | 'y' | 'e' | '\0' |
|---|---|---|---|---|---|---|---|---|
| Address | 13794104 |  |  |  |  |  |  |  |

| Name | str2 |
|---|---|
| Data | 13794104 |
| Address | 7339676 |

![](img/5da56a5669fd4a8f8500f652890826b3_23_0.png)

The diagram shows an array of char, str1, and a pointer to char, str2. I might create those using this code:

```c
char str1[] = "Hello";
char *str2 = "Goodbye";
```

str1 is the address of the character array "Hello" and it is also the address of the first char 'H' in that array: 7339688.

str2 (the pointer) has its own address (7339676) but its value – the data that the pointer 'contains' – is a different address (13794104) which is the address of the char array "Goodbye" and also of the first character 'G' in that array.

In this example, the array "Goodbye" does not have a name. It simply exists as some characters stored at an address. The only way to get at those characters is by using the pointer, str2, to find the location of the array of characters.

### Assigning an Address to a Pointer

If you still find this confusing, try playing around with the code in the sample program *ArraysAndAddresses*. For example, try this simple experiment. Assign the array `str1`, "Hello" (which is an address), to the pointer variable `str2`:

```
ArraysAndAddresses
str2 = str1;
```

When you run the program, this is what you'll see:

```
1125120548 1125120548 Hello
1125120584 1125120548 Hello
```

Now, assign the *address* of the array `str1` to `str2`:

```
str2 = &str1;
```

Run the program again, and you will see something very striking about the output: `str1` and `&str1` are equivalent. (While, of course, the actual addresses will no doubt be different from the ones I see (and, in fact, the addresses also change when I rebuild and run the program), the important thing to note is that whether I specify `str1` or `&str1` I end up assigning the *address* of `str1`. And the *value* of the pointer `str2` is set to the *address* of the array "Hello".

```
11992276 11992276 Hello
11992264 11992276 Hello
```

Now it is quite possible that your compiler will object to assigning the address using the `&` operator as in the example above and it may show you a warning. The point here is not to encourage you to assign `&str1` in this way but to show you that the array `str1` and the *address* of `str1` are one and the same thing.

## 3 – Indirection

I mentioned indirection in Chapter 1. ‘Indirection’ is the term used to describe the process of using a pointer to access the data stored at an address. The term ‘dereferencing’ is also used to describe this.

You may recall that the indirection operator is the ‘star’ *. In the code fragment that follows, I use the indirection operator to obtain the value of the integer to which the numPtr pointer is pointing. I then assign that value to the int variable, num:

```c
num = *numPtr;
```

Often in C you may want to use a pointer to access data to which some other pointer is pointing. When you follow a trail that leads from one pointer to another pointer (or even to several other pointers) in order to get at some data, we call this ‘multiple indirection’.

### Multiple Indirection

Let’s suppose you have a pointer variable called pi which points to an integer. You have another pointer variable, called ppi that points to the pointer variable, pi. When I declare pi as a pointer to an integer I write this:

```c
int *pi;
```

But when I declare ppi, as a pointer to a pointer to an integer, I have to use two indirection operators to show that this is a pointer-to-a-pointer like this:

```c
int **ppi;
```

You may wonder why on earth you’d want to do that. Well, multiple indirection can be used when working with lists and arrays. You might have lists of lists that are accessed using pointers to pointers. We’ll see examples of this sort of thing later in this book. Don’t worry about that for now, though. At the moment, all you need to know is how pointers to pointers actually work. Even if you don’t use these in your own programs, you need to be able to understand them if you see them in other people’s programs.

### Multiple Indirection with Integers

Let’s start by looking at a fairly simple example of multiple indirection. Here I declare an array to store three integers:

```
MultipleIndirection
#define LENGTH 3
int data[LENGTH];
```

This loop puts the integers 0, 1 and 2 into the data array:

```c
for (int i = 0; i < LENGTH; i++) {
    data[i] = i;
}
```

And *this* loop prints those values for me to check that everything is correct:

```c
for (int i = 0; i < LENGTH; i++) {
    printf("%d\n", data[i]);
}
```

### Levels of Indirection

Let’s see how to access those values using both *simple* indirection – that is, using a pointer to an integer – and *multiple* indirection: using a pointer to a *pointer* to an integer. I warn you in advance that, even though this is a very short program, you may need to stare at this code quite a while in order to understand what’s going on.

As shown in the preceding code fragments, I begin by creating an array called data, containing three integers, 0, 1, 2 (here its address in hexadecimal is 009CA480):

| data | 0 | 1 | 2 |
| --- | --- | --- | --- |
| 009CA480 |  |  |  |

I declare two pointer variables: pi which is a pointer to an int. And ppi which, as it is declared with two asterisks, is a pointer to a pointer to an int:

```c
int *pi;
int **ppi;
```

As we know, an array is an address. So I can simply assign the address of the data array (which is the same as the address of the array's first element, here the integer 0), to my pointer variable pi:

```
pi = data;
```

![](img/5da56a5669fd4a8f8500f652890826b3_28_0.png)

So now pi points to the address of the data array (or the first element of that array). I then assign the address of the pointer variable pi using the & address-of operator to my pointer-to-pointer variable ppi:

```
ppi = &pi;
```

So now:

- pi is a pointer which points to the data array.
- ppi points to the pointer, pi.

![](img/5da56a5669fd4a8f8500f652890826b3_28_1.png)

The for loop shown below iterates over all the elements of this three-element array – from the element at index 0 to the element at index 2. And it prints out various bits of information which we'll look at shortly:

