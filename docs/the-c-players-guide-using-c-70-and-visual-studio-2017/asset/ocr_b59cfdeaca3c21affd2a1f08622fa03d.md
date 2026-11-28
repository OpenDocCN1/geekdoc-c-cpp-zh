# The ‘float’, ‘double’, and ‘decimal’ Types

Creating variables with either of these types is pretty straightforward as well:

```
double pi = 3.14159265358979323846;
float anotherPi = 3.1415926f;
```

Take a close look at those two numbers. Obviously, the double version has more digits, which it can handle. But do you see what’s hanging out there at the end of the number we’ve used for the float? There’s a letter ‘f’.

In code, whenever we write out a value directly it is called a literal. When we say a = 3; the 3 is an integer literal. Here, when we put 3.1415926, it’s a floating point literal. When we use a floating point literal like this, the compiler assumes it is the double type. But knowing that the double type is a much bigger “box” that uses 8 bytes, we can’t just stuff that in a variable that is using the float type. It’s too big. Sticking the letter ‘f’ on the end of a floating point literal tells the C# compiler to treat it as a literal of the float type, instead of the double type. Note that we could use lower case ‘f’ or capital ‘F’ and get the same results.

While we’re on the subject, I want to point out that if we’re working with an integer literal, we can put lower case ‘l’ or upper case ‘L’ on the end to indicate that it is a long integer literal. Though, I’d recommend that you always use the upper case version (L) because lower case ‘l’ and the number ‘1’ look too much alike. So you could do this if you want:

```
long aBigNumber = 39358593258529L;
```

You are also able to stick a ‘u’ or ‘U’ on the end of an integer literal to show that it is supposed to be an unsigned integer literal:

```
ulong bigOne = 2985825802805280580UL;
```

Anyway, back to the float and double types. Both of these types follow standards that have been around for decades (see the IEEE 754 floating point arithmetic standard) and are a native part of many computers’ circuitry and programming languages.

C# provides another type, though, that doesn’t conform to ‘ancient’ standards. It’s the decimal type. This type was built with the idea of using it for calculations involving money. Because it doesn’t have the same hardware-level support that float and double have, doing math with it is substantially slower, but it doesn’t have the same issues with losing accuracy that float and double have. This type allows for the range ±1.0 x 10-28 up to ±7.9 x 10-29, but has 28 or 29 significant digits. Essentially, a smaller range overall, but much higher precision.

You can create variables using the decimal type in a way that is very similar to all of the other types that we’ve talked about. Similar to the float type, you’ll need to put an ‘m’ or ‘M’ at the end of any literals that you want to have be treated as the decimal type:

```
decimal number = 1.495m;
number = 14.4m;
```

| Type | Bytes | Range | Digits of Precision |
| :-- | :-- | :-- | :-- |
| float | 4 | ±1.0e-45 to ±3.4e38 | 7 |
| double | 8 | ±5e-324 to ±1.7e308 | 15-16 |
| decimal | 16 | ±1.0 x 10e-28 to ±7.9e28 | 28-29 |