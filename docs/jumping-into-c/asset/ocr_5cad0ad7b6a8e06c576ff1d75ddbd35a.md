and without having to worry about NULL pointers.

```
struct myBigStruct
{
    int x[ 100 ]; // big struct with lots of memory!
};

void takeStruct (myBigStruct& my_struct)
{
    my_struct.x[ 0 ] = "foo";
}
```

Since a reference refers to the original object at all times, you both avoid copying and can modify the original object passed in to the function. The above example demonstrates setting `my_struct.x[ 0 ]` so that the original structure that was passed in will contain "foo" once the function returns.

We just saw a way of writing a swap function with pointers, now let's see an even easier way of writing it with references:

```
void swap (int& left, int& right)
{
    int temp = right;
    right = left;
    left = temp;
}
```

Notice that this is far simpler than the equivalent with pointers. You can really think of a reference as just a stand-in for the original variable. Of course, the implementation of a reference by the compiler is to use pointers to store references; the actual getting of the data, the dereferencing, is done for you.

# References vs. pointers

References are a replacement for pointers when you need to refer to a variable by multiple names—such as when you want to pass arguments to a function without copying them, or when you want the function to be able to modify its parameters in a way that is visible to the caller.

References don't provide as much flexibility as pointers because they must always be valid. There is no way of indicating NULL; you cannot, using a reference, say that you don't have something valid. That's just not what references were designed for. Because references cannot represent NULL, you cannot build sophisticated data structures using references. We'll talk lots more about building data structures in the next few chapters; ask yourself each time if you could do the same thing with a reference.

One other difference is that once a reference is initialized, you cannot change the memory it refers to. A reference permanently refers to the same variable, which also limits their flexibility in building sophisticated data structures.

Throughout the rest of this book, I will use references where appropriate—almost always when taking an instance of a structure (or class, when we get to them) as an argument to a function. This pattern almost always looks like similar to this:

```
void (myStructType& arg);
```