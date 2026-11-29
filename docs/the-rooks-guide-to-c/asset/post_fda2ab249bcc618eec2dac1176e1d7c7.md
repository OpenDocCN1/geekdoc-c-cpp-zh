
## Chapter 9

## Data Types and Conversion

Suppose you need to carry two products across a farmyard: apples and water. The container you choose would depend on the product, and how much of the product you have to move. You might choose a small hand basket to carry a few apples, and a larger bushel basket to carry a large number of apples. Similarly, you could use a one-gallon bucket or a five-gallon bucket, depending on how much water you expected to move.

In a similar way, we choose data types to describe the type of data we would like to store in a variable, and “how much” of that data we expect to store.

Every variable has a **data type** which describes the range of possible values that may be stored in the variable. The C++ language defines a handful of basic types, some of which were discussed in Chapter 4. These types, their sizes (which may vary depending on the operating system), and the range of possible values can be found in Table 9.1. Additionally, the C++11 standard provides for the `long long` `int` data type as described in Table 9.2.

Several of the integer types have unsigned versions, which may only contain values greater than or equal to zero. The **floating-point types** do not have unsigned versions, as the sign is part of the standard that defines how these variables are represented in memory.

|  |  |  |
|---|---|---|
| bool | 1 byte | true or false |
| char | 1 byte | −128 to 127 |
| short int (short) | 2 bytes | −32,768 to 32,767 |
| int | 4 bytes | −2,147,483,648 to 2,147,483,647 |
| long int (long) | 4 bytes | −2,147,483,648 to 2,147,483,647 |
| float | 4 bytes | See “Floating-point Types” below |
| double | 8 bytes | See “Floating-point Types” below |
| long double | 8 bytes¹ | See “Floating-point Types” below |

Table 9.1: Common data types and their ranges of values

| Type | Size | Range of Values |
|---|---|---|
| long long int (long long) | 8 bytes | −9,223,372,036,854,775,808 to 9,223,372,036,854,775,807 |

Table 9.2: C++11’s long long int data type

### 9.1 Floating-point types

Floating-point types are used to represent numbers that are not whole integers. For example:

```
float f = 3.35;
```

Variables of type `float` and of type `double` store these numbers in similar components as scientific notation, so the above value could be represented as 335 × 10^−2. The first part, 335, (sometimes called the *coefficient* or *significand*) is stored separately from the second part, −2, (called the *exponent*).

The types can represent different ranges of significand and exponents, as shown in Table 9.4.

¹A `long double` might be stored as an 80-bit extended precision type, but this is dependent on the compiler. Variables of this type will be at least as large as a `double`.

| Type | Size | Range of Values |
| :--- | :--- | :--- |
| unsigned char | 1 byte | 0 to 255 |
| unsigned short | 2 bytes | 0 to 65,535 |
| unsigned int | 4 bytes | 0 to 4,294,967,295 |
| unsigned long | 4 bytes | 0 to 4,294,967,295 |
| unsigned long long² | 8 bytes | 0 to 18,446,744,073,709,551,615 |

Table 9.3: Unsigned types

| Type | Exponent Range | Significand Range |
| :--- | :--- | :--- |
| float | 0 to 255 | 2²⁵, 8,388,608 possible values |
| double | 0 to 2,048 | 2⁵², 4,503,599,627,370,496 possible values |
| long double | 0 to 2,048 | 2⁵², 4,503,599,627,370,496 possible values |

Table 9.4: Floating point types

In fact, we can use scientific notation in conjunction with floating-point variables. The previous code that assigned a value to f can also be written as:

```
float f = 335e-2; // Sets f to 3.35
```

Both float and double include a few special values that represent non-numeric results, such as infinity, negative infinity, and NaN (Not a Number).

```
float g = 10.0 / 0.0; // g is set to infinity
float h = g * -1.0; // h is set to negative infinity
float i = g / h;
// Since infinity divided by negative infinity is
// undefined, the result of the division is not a
// number, and i is set to NaN
```

²This data type is found in the C++11 standard.

### 9.2 Other types introduced by C++11

C++11 provides the `cstdint` library, which defines several additional types that may be convenient. These types are listed in Table 9.5.

| Type | Purpose | Unsigned version |
| --- | --- | --- |
| `intmax_t` | The integer of maximum size supported on the platform | `uintmax_t` |
| `int8_t` | An integer of exactly 8 bits | `uint8_t` |
| `int16_t` | An integer of exactly 16 bits | `uint16_t` |
| `int32_t` | An integer of exactly 32 bits | `uint32_t` |
| `int64_t` | An integer of exactly 64 bits | `uint64_t` |

Table 9.5: Data types found in C++11's `cstdint` library

These types are provided in part because the basic types like `int` and `short` are not guaranteed to be of any particular size, which can cause problems when compiling the same code on different platforms.

### 9.3 Conversion Between Types

It is sometimes necessary to convert a variable of one type to another, perhaps in order to pass the variable to a function that doesn't support the variable's original type. Here is an example of a variable of type `int` being converted (automatically) to a `double`:

```cpp
int x = 2;
double y;
y = x;  // Type conversion: the integer 2 is converted
        // to the double 2.0
cout << "y = " << y << endl;  // This prints y = 2
```

This example demonstrates a **widening conversion**, since any possible value of `x` can be represented in `y`. On the other hand, we can do the reverse conversion:

```cpp
int x;
double y = 2.0;
x = y;  // Type conversion: the double 2.0 is converted
        // to the int 2
cout << "x = " << x << endl;  // This prints x = 2
```

This code compiles and runs, but the compiler produces the following warning:

warning: converting to 'int' from 'double'

The compiler has a good reason for this warning: not all possible values that can be represented in a double can be represented in an int. We refer to this as a narrowing conversion. If we change the code slightly, we can see where problems can occur:

```cpp
int x;
double y = 2.9;
x = y; // Type conversion: the double 2.9 is converted
       // to the int 2
cout << "x = " << x << endl; // This prints x = 2
```

Because integers cannot represent the numbers after the decimal point, they are simply dropped. This might seem counterintuitive, as we might expect the values to be rounded up from 2.9 to 3. Fortunately, C++11 provides a round() function in the ` <cmath> ` library that returns the integer closest to the passed parameter:

```cpp
int x;
double y = 2.9;
x = round(y);
// round(y) returns the double 3.0 (the closest integer
// to the passed parameter) This double is then
// converted to the int 3
cout << "x = " << x << endl; // This prints x = 3
```

### 9.4 Coercion & Casting

The examples in the previous section relied on the compiler to perform the conversions from int to double and double to int. This implicit, automatic conversion is often referred to as **coercion**, and can be found in the following example:

```cpp
int z = 3.3 + 4.8; // z is set to the integer 8
                   // (coerced from the double 8.1)
```

The compiler still warns us that it is converting the double to an int. In this case, we know that we want an integer value, so we can tell the compiler to explicitly convert the doubles to ints using *explicit casts*, as follows:

```cpp
int z = (int)3.3 + (int)4.8; // z is set to 7
```

We enclose the “target” type in parentheses (in this case, int) and place it before the value or expression we want to convert. Doing this removes the warning that the compiler produces when it coerces the double to int. The above still isn't quite what we want, though, since the individual doubles are converted to 3 and 4, respectively. (Remember that converting from a double to an int drops the part after the decimal point rather than rounding!) It would be better to convert the result of the addition, rather than the individual values, like this:

```cpp
int z = (int)(3.3 + 4.8); // z is set to 8
```

### 9.5 Automatic Types in C++11

C++11 introduces the auto data type, which leaves the determination of a variable's type up to the compiler. At compile time, the data type of the value that is assigned determines the data type that replaces the auto type. Some of the syntax in the second line below may be unfamiliar—for a description of what's happening there, refer to Chapter 19.

```cpp
auto myVar = 3;          // myVar is an int
auto myVar2 = &myVar;    // myVar2 is an int *
auto myVar3 = 'L';       // myVar3 is a char
```

The decltype operator is another new feature, which extracts types from objects and is used in a similar way as auto:

```cpp
auto myVar = 3;              // myVar is an int
decltype(myVar) myVar4;      // myVar4 is an int
decltype(myVar < 1) myVar5;  // myVar5 is a bool
```

In these examples, it is easy to determine the types assigned to the variable, but the power of auto is in conjunction with complicated types like iterators of container objects as discussed more in Chapter 23. Here is an example:

```cpp
std::vector<int> v;  // Create a vector of integers
v.push_back(2);      // Add an element containing 2 to the vector
v.push_back(8);      // Add an element containing 8 to the vector
auto myIterator = v.begin();
// The above is equivalent to:
// std::vector<int>::iterator myIterator = v.begin();
```
