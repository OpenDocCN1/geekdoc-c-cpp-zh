
addr 1 bin: 1000_0000_0000_0000_0000_0000_0000_0001, dec: -2147483647,
hex: 80000001
addr 2 bin: 1000_0000_0000_0000_0000_0000_0000_0010, dec: -2147483646,
hex: 80000002
addr 3 bin: 1000_0000_0000_0000_0000_0000_0000_0011, dec: -2147483645,
hex: 80000003

## TYPE SAFETY

Chapter 1, ".NET Applications and Tools," noted that the Intermediate Language (IL) enforces strong type safety upon its code. Strong typing enables many of the services provided by .NET, including security and language interoperability. As you would expect from a language compiled into IL, C# is also strongly typed. Among other things, this means that data types are not always seamlessly interchangeable. This section looks at conversions between primitive types.

> NOTE C# also supports conversions between different reference types and allows you to define how data types that you create behave when converted to and from other types. Both of these topics are discussed later in this chapter.
> 
> Generics, however, enable you to avoid some of the most common situations in which you would need to perform type conversions. See Chapter 5, “Generics,” and Chapter 10 for details.

## Type Conversions

Often, you need to convert data from one type to another. Consider the following code:

```
byte value1 = 10;
byte value2 = 21;
byte total;
total = value1 + value2;
Console.WriteLine(total);
```

When you attempt to compile these lines, you get the following error message:

```
Cannot implicitly convert type 'int' to 'byte'
```

The problem here is that when you add 2 bytes together, the result is returned as an int, not another byte. This is because a byte can contain only 8 bits of data, so adding 2 bytes together could very easily result in a value that cannot be stored in a single byte. If you want to store this result in a byte variable, you have to convert it back to a byte. The following sections discuss two conversion mechanisms supported by C#—implicit and explicit.

## Implicit Conversions

Conversion between types can normally be achieved automatically (implicitly) only if you can guarantee that the value is not changed in any way. This is why the previous code failed; by attempting a conversion from an int to a byte, you were potentially losing 3 bytes of data. The compiler won’t let you do that unless you explicitly specify that’s what you want to do. If you store the result in a long instead of a byte, however, you will have no problems:

```
byte value1 = 10;
byte value2 = 21;
long total; // this will compile fine
total = value1 + value2;
Console.WriteLine(total);
```

Your program has compiled with no errors at this point because a long holds more bytes of data than a byte, so there is no risk of data being lost. In these circumstances, the compiler is happy to make the conversion for you, without needing to ask for it explicitly.

The following table shows the implicit type conversions supported in C#:

| FROM | TO |
| :--- | :--- |
| sbyte | short, int, long, float, double, decimal, BigInteger |
| byte | short, ushort, int, uint, long, ulong, float, double, decimal, BigInteger |
| short | int, long, float, double, decimal, BigInteger |
| ushort | int, uint, long, ulong, float, double, decimal, BigInteger |
| int | long, float, double, decimal, BigInteger |
| uint | long, ulong, float, double, decimal, BigInteger |
| long | float, double, decimal, BigInteger |
| ulong | float, double, decimal, BigInteger |
| float | double, BigInteger |
| char | ushort, int, uint, long, ulong, float, double, decimal, BigInteger |

> **NOTE** BigInteger is a struct that contains a number of any size. You can initialize it from smaller types, pass a number array to create one big number, or parse a string for a huge number. This type implements methods for mathematical calculations. The namespace for BigInteger is System.Numeric.

As you would expect, you can perform implicit conversions only from a smaller integer type to a larger one, not from larger to smaller. You can also convert between integers and floating-point values; however, the rules are slightly different here. Though you can convert between types of the same size, such as int/uint to float and long/ulong to double, you can also convert from long/ulong back to float. You might lose 4 bytes of data doing this, but it only means that the value of the float you receive will be less precise than if you had used a double; the compiler regards this as an acceptable possible error because the magnitude of the value is not affected. You can also assign an unsigned variable to a signed variable as long as the value limits of the unsigned type fit between the limits of the signed variable.

Nullable types introduce additional considerations when implicitly converting value types:

- Nullable types implicitly convert to other nullable types following the conversion rules described for non-nullable types in the previous table; that is, `int?` implicitly converts to `long?`, `float?`, `double?`, and `decimal`.
- Non-nullable types implicitly convert to nullable types according to the conversion rules described in the preceding table; that is, `int` implicitly converts to `long?`, `float?`, `double?`, and `decimal?`.
- Nullable types do not implicitly convert to non-nullable types; you must perform an explicit conversion as described in the next section. That’s because there is a chance that a nullable type will have the value `null`, which cannot be represented by a non-nullable type.

## Explicit Conversions

Many conversions cannot be implicitly made between types, and the compiler returns an error if any are attempted. The following are some of the conversions that cannot be made implicitly:

- int to short—Data loss is possible.
- int to uint—Data loss is possible.
- uint to int—Data loss is possible.
- float to int—Everything is lost after the decimal point.
- Any numeric type to char—Data loss is possible.
- decimal to any numeric type—The decimal type is internally structured differently from both integers and floating-point numbers.
- int? to int—The nullable may have the value null.

However, you can explicitly carry out such conversions using casts. When you cast one type to another, you deliberately force the compiler to make the conversion. A cast looks like this:

```
long val = 30000;
int i = (int)val; // A valid cast. The maximum int is 2147483647
```

You indicate the type to which you are casting by placing its name in parentheses before the value to be converted. If you are familiar with C, this is the typical syntax of casts. If you are familiar with the C++ special cast keywords such as static_cast, note that these do not exist in C#; you have to use the older C-type syntax.

Casting can be a dangerous operation to undertake. Even a simple cast from a long to an int can cause problems if the value of the original long is greater than the maximum value of an int:

```
long val = 300000000;
int i = (int)val; // An invalid cast. The maximum int is 2147483647
```

In this case, you get neither an error nor the result you expect. If you run this code and output the value stored in i, this is what you get:

-1294967296

It is good practice to assume that an explicit cast does not return the results you expect. As shown earlier, C# provides a checked operator that you can use to test whether an operation causes an arithmetic overflow. You can use the checked operator to confirm that a cast is safe and to force the runtime to throw an overflow exception if it is not:

```
long val = 300000000;
int i = checked((int)val);
```

Bearing in mind that all explicit casts are potentially unsafe, take care to include code in your application to deal with possible failures of the casts. Chapter 14, “Errors and Exceptions,” introduces structured exception handling using the try and catch statements.

Using casts, you can convert most primitive data types from one type to another; for example, in the following code, the value 0.5 is added to price, and the total is cast to an int:

```
double price = 25.30;
int approximatePrice = (int)(price + 0.5);
```

This gives the price rounded to the nearest dollar. However, in this conversion, data is lost—namely, everything after the decimal point. Therefore, such a conversion should never be used if you want to continue to do more calculations using this modified price value. However, it is useful if you want to output the approximate value of a completed or partially completed calculation—if you don’t want to bother the user with a lot of figures after the decimal point.
