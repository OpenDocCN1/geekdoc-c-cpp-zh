![](bbox=[0.16, 0.06, 0.84, 0.21])

# FIGURE 10.1 C++ Simple Types

# Numeric Types

The integral types char, short, int, and long represent nothing more than integers of different sizes. Similarly, the floating-point types float, double, and long double simply refer to floating-point numbers of different sizes. What do we mean by sizes?

In C++, sizes are measured in multiples of the size of a char. By definition, the size of a char is 1. On most—but not all—computers, the 1 means one byte. (Recall from Chapter 1 that a byte is a group of eight consecutive bits [1s or 0s].)

Let's use the notation sizeof(SomeType) to denote the size of a value of type SomeType. Then, by definition, sizeof( char ) = 1. Other than char, the sizes of data objects in C++ are machine dependent. On one machine, it might be the case that

```
sizeof( char ) = 1
sizeof( short ) = 2
sizeof( int ) = 4
sizeof( long ) = 8
```

On another machine, the sizes might be as follows:

```
sizeof( char ) = 1
sizeof( short ) = 2
sizeof( int ) = 2
sizeof( long ) = 4
```

Despite these variations, the C++ language guarantees that the following statements are true:

+   - 1 <= sizeof( char ) <= sizeof( short ) <= sizeof( int ) <= sizeof( long ).
+   - 1 <= sizeof( bool ) <= sizeof( long ).
+   - sizeof( float ) <= sizeof( double ) <= sizeof( long double ).
+   - A char is at least 8 bits.
+   - A short is at least 16 bits.
+   - A long is at least 32 bits.

For numeric data, the size of a data object determines its range of values. We showed a table of the range of values for numeric data types in Chapter 3 on page 95. Be careful: The actual range of values of a numeric data type is

> Range of values The interval within which values of a numeric type must fall, specified in terms of the largest and smallest allowable values.