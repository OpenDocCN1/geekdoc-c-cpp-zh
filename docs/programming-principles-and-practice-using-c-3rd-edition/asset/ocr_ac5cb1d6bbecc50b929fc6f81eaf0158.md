one of the very few protections offered by the compiler at this low level of programming.

We are really close to the hardware here. This is not a particularly comfortable place to be for a programmer. We have only a few primitive operations available and hardly any support from the language or the standard library. However, we had to get here to know how higher-level facilities, such as vector, are implemented. We need to understand how to write code at this level because not all code can be “high-level” (PPP2,Ch25). Also, we might appreciate the convenience and relative safety of the higher levels of software once we have experienced their absence. Our aim is always to work at the highest level of abstraction that is possible given a problem and the constraints on its solution. In this chapter and in Chapter 16 to Chapter 18, we show how to get back to a more comfortable level of abstraction by implementing a Vector.

# 15.3.1 The sizeof operator

So how much memory does an int really take up? A pointer? The operator sizeof answers such questions:

```
void sizes(char ch, int i, int *p)
{
    cout << "the size of char is " << sizeof(char) << " < " << sizeof(ch) << " < 'n";
    cout << "the size of int is " << sizeof(int) << " < " << sizeof(i) << " < 'n";
    cout << "the size of int* is " << sizeof(int*) << " < " << sizeof(p) << " < 'n";
}
```

As you can see, we can apply sizeof either to a type name or to an expression; for a type, sizeof gives the size of an object of that type, and for an expression, it gives the size of the type of the result. The result of sizeof is a positive integer and the unit is sizeof(char), which is defined to be 1. Typically, a char is stored in a byte, so sizeof reports the number of bytes.

**TRY THIS**
Execute the example above and see what you get. Then extend the example to determine the size of bool, double, and some other type.

The size of a type is not guaranteed to be the same on every implementation of C++. These days, sizeof(int) is typically 4 on a laptop or desktop machine. With an 8-bit byte, that means that an int is 32 bits. However, embedded systems processors with 16-bit ints and high-performance architectures with 64-bit ints are common.

How much memory is used by a vector? We can try

```
vector<int> v(1000); // vector with 1000 elements of type int
cout << "the size of vector<int>(1000) is " << sizeof(v) << '\n';
```

The output will be something like

```
the size of vector<int>(1000) is 20
```

The explanation will become obvious over this chapter and the next (see also §16.1.1), but clearly, sizeof is not counting the vector elements.