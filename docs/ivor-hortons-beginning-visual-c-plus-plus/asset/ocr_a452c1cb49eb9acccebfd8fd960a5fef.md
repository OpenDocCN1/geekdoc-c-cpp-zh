```
long bigNumber = 1000000L;
long largeValue = 0L;
```

Of course, you could also use functional notation when specifying the initial values:

```
long bigNumber(1000000L);
long largeValue(0L);
```

These statements declare the variables bigNumber and largeValue with initial values 10000000 and 0, respectively. The letter L appended to the end of the literals specifies that they are integers of type long. You can also use the small letter l for the same purpose, but it has the disadvantage that it is easily confused with the digit 1. Integer literals without an L appended are of type int.

> **NOTE** You must not include commas when writing large numeric values in a program. In text, you might write the number 12,345, but in your program code, you must write this as 12345.

Integer variables declared as long in Visual C++ 2010 occupy 4 bytes and can have values from –2,147,483,648 to 2,147,483,647. This is the same range as for variables declared as type int.

> **NOTE** With other C++ compilers, variables of type long (which is the same as type long int) may not be the same as type int, so if you expect your programs to be compiled in other environments, don't assume that long and int are equivalent. For truly portable code, you should not even assume that an int is 4 bytes (for example, under older 16-bit versions of Visual C++, a variable of type int was 2 bytes).

If you need to store integers of an even greater magnitude, you can use variables of type long long:

```
long long huge = 100000000LL;
```

Variables of type long long occupy 8 bytes and can store values from –9223372036854775808 to 9223372036854775807. The suffix to identify an integer constant as type long long is LL or ll, but the latter is best avoided.

# Character Data Types

The char data type serves a dual purpose. It specifies a one-byte variable that you can use either to store integers within a given range, or to store the code for a single ASCII character, which is the American Standard Code for Information Interchange. You can declare a char variable with this statement:

```
char letter = 'A';
```