

arrays, though, you need to free the memory pointed to by p_numbers whereas you never want to free a pointer pointing to a statically declared array. To free the memory, there is a special syntax for the delete operator:

```
delete[] p_numbers;
```

The brackets tell the compiler that the pointer points to an array of values, rather than a single value.

Now for the example you've been waiting for—dynamically determining how much memory you need:

```
int count_of_numbers;
cin >> count_of_numbers;
int *p_numbers = new int [ count_of_numbers ];
```

This code asks the user how many numbers are needed and then uses that variable to determine the size of the dynamically allocated array. In fact, we don't even need to know up-front the exact number—we can just reallocate the memory as the values grow. This means we'll be doing some extra copying, but it's possible. Let's look at a program that demonstrates this technique. Let's have this program read in numbers from the user, and if the user enters more numbers than can fit in the array, we'll resize it.

```
#include <iostream>

using namespace std;

int *growArray (int* p_values, int cur_size);

int main ()
{
  int next_element = 0;
  int size = 10;
  int *p_values = new int [ size ];
  int val;
  cout << "Please enter a number: ";
  cin >> val;
  while ( val > 0 )
  {
    if ( size == next_element + 1 )
    {
      // now all we need to do is implement growArray
      p_values = growArray( p_values, size );
    }
    p_values[ next_element ] = val;
    cout << "Please enter a number (or 0 to exit): ";
    cin >> val;
  }
}
```

Sample Code 36: resize_array.cpp

Let's think about how to grow the array for a moment. What do we need to do? We can't just ask to extend the memory we have—unlike Excel, you can't add an entire new column when you want more space. We have to request more memory and copy over the old values.

Another question is how much memory we should get—it would be inefficient to grow the array by a single integer at a time. It would cause a lot of unnecessary memory allocations—you won't run out of memory, but it will slow things down. A good strategy is to take the current size of the array, and double it. This won't waste too much space if we stop reading in new values—it won't use more than twice what's in use—and it means we won't have to constantly reallocate memory. Clearly we need to know the current size of the array, as well as the original array of values to copy them.

```
int *growArray (int* p_values, int cur_size)
{
    int *p_new_values = new int [ cur_size * 2 ];
    for ( int i = 0; i < cur_size; ++i )
        p_new_values[ i ] = p_values[ i ];
    delete p_values;
    return p_new_values;
}
```

Sample Code 37: resize_array.cpp (continued)

Notice how this code is careful to delete the value in p_values after it finishes copying the data from that array—otherwise, we'd leak memory since we are overwriting the pointer that holds our array upon the return from growArray.

## Multidimensional arrays

Resizing a single big array is very useful, a technique that you'll definitely want to remember. Sometimes, though, you want to do more than work with a single big array. Remember how exciting it was when we talked about multidimensional arrays? Wouldn't it be nice to be able to choose the size for our multidimensional arrays? We can do this, and it's a very good exercise for helping you really deeply understand pointers, in addition to being useful. It does, however, require some additional background to really understand. The next couple of sections of this chapter will cover the background and then finally show you how you can allocate multi-dimensional data structures dynamically.

## Pointer arithmetic

This section is going to go a bit deeper into pointers, and it may flex your mind! But these concepts, while challenging, will start to make sense. If you don't understand this section the first time around—reread it. If you can understand everything in this section, including the allocation of two-dimensional arrays, you are going to be in great shape to understand pretty much everything about pointers. So yeah, it's a little tough, and unlike some sections, the payoff isn't immediately obvious, but by taking a bit of time to understand this stuff, you'll spend less time on the rest of the book. Trust me.

Let's talk a little bit about memory addresses and how to think about them. Pointers represent memory addresses, and memory addresses are ultimately just numbers. So just like numbers, you can actually perform some mathematical operations on pointers—for example, adding a number and a pointer, or subtracting two pointers. Why might you want to do this? For one thing, there are times when you want to write a block of memory, and you know the exact offset into which you wish to place a value. If that all sounds like gobbleygook, you've already run across this situation quite frequently—arrays!

As it turns out, when you write:

```
int x [ 10 ];
x[ 3 ] = 120;
```

You are performing **pointer arithmetic** to set the 3<sup>rd</sup> memory slot to the value 120. The bracket operator is just **syntactic sugar**—a term meaning special, simplified syntax—for doing pointer arithmetic. You can perform the same operation by writing:

```
* ( x + 3 ) = 120;
```

Let's break down what is going on here—amazingly (or confusingly), this is _not_ adding 3 to the value of x, it is adding 3 * sizeof( int ). sizeof is a special keyword that gives you the size, in bytes, of a variable of type. This is something you often need to do when working with memory. Pointer arithmetic always adds "slots" of memory rather than treating the pointer like a number (just like using the brackets of an array gives you access to a particular array slot). Adding in increments of the variable size prevents you from accidentally using pointer arithmetic to write (or read) between two values (for example, the last two bytes of one slot and the first two bytes of another).<sup>29</sup>

In most cases, you should just use array syntax rather than trying to get the pointer arithmetic correct. It's very hard to keep straight the math that is going on when you are doing pointer arithmetic, and it's easy to forget that you aren't adding slots of memory instead of individual bytes. However, understanding pointer arithmetic will make it easier for you to do some pretty sophisticated stuff, and we'll need all of that power in later chapters. It will also help you understand how to dynamically allocate multi-dimensional arrays.

## Understanding two dimensional arrays

Before we get to allocating multi-dimensional arrays, you need to know what it really means to be a multidimensional array—again, this is a section that you should really make an effort to understand despite the difficulty. It _will_ pay off.

Let's start with an odd curiosity: when you declare that a function takes a two dimensional array as an argument, you always need to provide the size not of both the parts of the array but just the second.

You can either provide both sizes:

```
int sumTwoDArray( int array[ 4 ][ 4 ] );
```

Or one size:

```
int sumTwoDArray( int array[][ 4 ] );
```

But you can never omit both sizes:

```
int sumTwoDArray( int array[][] );
```

By the way, you can also subtract two pointers, in order to compute their distance. Again the distance will be the number of slots, rather than the number of bytes. (For this reason, you cannot subtract two pointers of different types because they may have different sized slots.) I very rarely see subtraction between pointers, though. It's never possible to add pointers, since you can only add a pointer and an offset. (Isn't it interesting that subtracting pointers and adding pointers results in different types of value?)

Nor can you put only the first size:

```
int sumTwoDArray( int array[ 4 ][ ] );
```

What's happening is that only certain sizes are needed to do the correct pointer arithmetic! Two dimensional arrays are actually laid out flat in memory—the compiler lets you, the programmer, treat it as a square block of memory, but it's really just a linear collection of addresses. The way the compiler does this is by transforming an array access, like `array[ 3 ][ 2 ]` into a position in memory. Here's an easy way to think about it. If you visualize an array like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_152_0.png)

The array is actually laid out in memory like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_152_1.png)

In order to use `array[ 3 ][ 2 ]` (which is located somewhere into the blue section), the compiler needs to access memory three rows down (past the magenta, yellow and green rows) and two columns across. To go three rows down with each row being four integers wide, we have to go 4 * 3 integer slots, and then add 2 more integer slots (to get to the 3rd element in the last row).

In other words, `array[ 3 ][ 2 ]` turns into this pointer arithmetic:

```
* (array + 3 * <width of array> + 2)
```

Now you can see that we need the width of the array—without it, the math won't work. And the second dimension of a two-dimensional array is the width. You can't do the same thing with the height of the array because of how the data is physically laid out in memory. (The height would be needed if the array were laid out in the other direction, by row.) Because of this, you can actually take as a function argument an array with a variable length for the height of the array, but the second dimension must always be fully specified. In fact, for any multidimensional array, you must specify the sizes for all dimensions except the height. You can think of a single dimensional array as just a special case of an array that only has a height.

Unfortunately, because a hard-coded width is required when declaring a two-dimensional array, dynamically allocating a two-dimensional array with an arbitrary width requires one more feature of C++, pointers to pointers.

## Pointers to pointers

In addition to pointing to normal data, pointers can also point to other pointers. A pointer, after all, like any other variable, has an address that you can access.

To declare a pointer-to-pointer, you write:

```
int **p_p_x;
```

