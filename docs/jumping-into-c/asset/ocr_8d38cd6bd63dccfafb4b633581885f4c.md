will print out

```
2.72
1.41
```

You might wonder what happens if you print a number with more digits before the decimal point than the precision provided to setprecision. The answer depends on whether you are printing a floating point number or an integer. An integer is printed in full, and a floating point number is printed in scientific notation with the requested number of digits:

```
cout << setprecision( 2 ) << 1234.0 << endl;
```

Results in the text

```
1.2e3
```

That e3, by the way, is the same thing as writing 10³.

While

```
cout << setprecision( 2 ) << 1234 << endl;
```

Results in the text

```
1234
```

# What do you do about money?

You might have noticed that so far, there really hasn't been a good way of printing numbers that represent money, where you typically want to always have two decimal places, but you never want to have any rounding.

The short answer is that you probably shouldn't store money in a double anyway! The reason is that double values are not perfectly precise, so small rounding errors can get introduced, shaving off parts of a cent here or there. For most applications, a better way to store money is to store the total number of cents in an integer. When you want to display the value, for perfect precision, you can then divide by 100 to get the number of dollars, and use modulus to get the number of cents, and display each value separately.

```
int cents = 1001; // $10.01
cout << cents / 100 << "." << cents % 100;
```

It would, of course, make sense to create a standard helper function that does this calculation for you and a class that stores money, hiding the precise details of what numerical format is used.

# Output in different bases

When programming, you frequently want to display numbers in octal or hexadecimal. You can use the setbase function to do so. When inserted into a stream, setbase sets the base to 8, 10, or 16. For instance,