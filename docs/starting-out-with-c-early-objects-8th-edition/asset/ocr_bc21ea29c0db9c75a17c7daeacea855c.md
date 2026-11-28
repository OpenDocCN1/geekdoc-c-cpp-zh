# Introduction

There are many times when a programmer needs to use type casts to tell the compiler to convert the type of an expression to another type. For example, suppose that you have the sum of n integer values in an integer variable sum, and would like to compute the average and store it in a variable average of type float. In this case, you must tell the compiler to first convert sum to double before performing the division by using a type cast:

```
double average;
average = (double)sum / n;
```

This type of casting is called the C-style of casting. Alternatively, you can use the newer C++ functional style of casting:

```
double average;
average = double(sum) / n;
```

The functional style of casting will work for primitive built-in types such as char, float, int and double, as well as for user-defined class types that provide convert constructors. The effect of functional style casting is in most cases the same as that of C-style casting.

Another example of casting occurs frequently in reading from an I/O device (perhaps a modem, a network connection, or a disk) from which data arrives as a stream of bytes. In this case, to store the data in a data item of some type, say a structure

```
struct PersonData
{
    char name[20];
    int age;
};
PersonData data;
```