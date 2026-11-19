+   - f – standard decimal notation for a floating point value,
+   - g – uses either e or f formatting depending on the number, the precision, and the width,
+   - s – a string,
+   - x – hexadecimal formatting for an integer.

Here is an example using the variables above with spaces between them.

```
scala> printf("%s %s %d",g.name,classSize)
6.670000e-11 Mark 20
```

By default, the scientific notation displays a significant number of trailing zeros. It is possible to specify the width, in characters, of values by putting a number between the percent sign and the conversion. For fractional numbers, precision can also be specified by putting a dot and the number of digits of precision that are desired. Here are some examples showing that.

```
scala> printf("%1.2e %s %d",g.name,classSize)
6.67e-11 Mark 20
scala> printf("%19.2e %s %d",g.name,classSize)
6.67e-11 Mark 20
scala> printf("%19f %s %d",math.Pi.name,classSize)
3.141593 Mark 20
```

By default, values are right-aligned when the width is larger than the number of characters displayed. This can be changed by putting a flag after the percent sign. The - flag says you want the value left-aligned. The comma flag says that you want proper regional separators put in long numbers. Examples of both of these are shown here.

```
scala> printf("%-19f %s %d",math.Pi.name,classSize)
3.141593 Mark 20
scala> printf("%,19d %s %d",Int.MaxValue,name,classSize)
2,147,483,647 Mark 20
```

# 9.5 Use Case: Simple Encryption

To demonstrate the use of files, we will write some very basic encryption and decryption scripts. At this point we will not be using any serious cryptography methods. Over time we can build our way up to that. For now we will work with some simpler methods. They will probably stop others from reading your stuff, but you would not want to use them to access your bank accounts.