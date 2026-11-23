runtime assumes that if you are using pointers, you know what you are doing and are not worried about possible overflows.

# Casting Between Pointer Types

You can also explicitly convert between pointers pointing to different types. For example, the following is perfectly legal code:

```
byte* abyte = 8;
byte* pbyte = abyte;
double* pdouble = (double*)pbyte;
```

However, if you try something like this, be careful. In this example, if you look at the double value pointed to by pdouble, you are actually looking up some memory that contains a byte (abyte), combined with some other memory, and treating it as if this area of memory contained a double, which does not give you a meaningful value. However, you might want to convert between types to implement the equivalent of a C union, or you might want to cast pointers from other types into pointers to abyte to examine individual bytes of memory.

# void Pointers

If you want to maintain a pointer but not specify to what type of data it points, you can declare it as a pointer to a void:

```
int* pointerToInt;
void* pointerToVoid;
pointerToVoid = (void*)pointerToInt;
```

The main use of this is if you need to call an API function that requires void* parameters. Within the C# language, there isn't a great deal that you can do using void pointers. In particular, the compiler flags an error if you attempt to de-reference a void pointer using the * operator.

# Pointer Arithmetic

It is possible to add or subtract integers to and from pointers. However, the compiler is quite clever about how it arranges this. For example, suppose that you have a pointer to an int and you try to add 1 to its value. The compiler assumes that actually mean you want to look at the memory location following the int, and hence it increases the value by 4 bytes—the size of an int. If it is a pointer to a double, adding 1 actually increases the value of the pointer by 8 bytes, the size of a double. Only if the pointer points to a byte or abyte (1 byte each) does adding 1 to the value of the pointer actually change its value by 1.

You can use the operators +, -, +=, -=, ++, and -- with pointers, with the variable on the right side of these operators being a long or ulong.

NOTE It is not permitted to carry out arithmetic operations on void pointers.

For example, assume the following definitions:

```
uint u = 3;
byte b = 8;
double d = 10.0;
uint* puint = &u; // size of a uint is 4
byte* pbyte = &b; // size of a byte is 1
double* pdouble = &d; // size of a double is 8
```