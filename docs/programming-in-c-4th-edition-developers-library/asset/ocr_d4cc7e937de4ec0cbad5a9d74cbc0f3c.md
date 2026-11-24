Click here to view code image

```
144abcde   736.55   (wine and cheese)
```

the value 144 is stored in i1; the five characters abcde are stored in the character array text; the floating value 736.55 is matched but not assigned; and the character string " (wine" is stored in string, terminated by a null. The next call to scanf () picks up where the last one left off. So, a subsequent call such as

Click here to view code image

```
scanf ( "%s %s %i", string2, string3, &i2);
```

has the effect of storing the character string "and" in string2 and the string "cheese) " in string3, and causes the function to wait for an integer value to be typed.

Remember that scanf expects pointers to the variables where the values that are read in are to be stored. You know from Chapter 10, "Pointers," why this is necessary—so that scanf () can make changes to the variables; that is, store the values that it reads into them. Remember also that to specify a pointer to an array, only the name of the array needs be specified. So, if text is defined as an appropriately sized array of characters, the scanf () call

```
scanf ( "%80c", text );
```

reads the next 80 characters from the input and stores them in text.

The scanf () call

```
scanf ( "%[^/]", text );
```

indicates that the string to be read can consist of any character except for a slash. Using the preceding call on the following line of text

```
(wine and cheese)/
```

has the effect of storing the string " (wine and cheese) " in text because the string is not terminated until the / is matched (which is also the character read by scanf on the next call).

To read an entire line from the terminal into the character array buf, you can specify that the newline character at the end of the line is your string terminator:

```
scanf ( "%[^\n]%n", buf );
```

The newline character is repeated outside the brackets so that scanf () matches it and does not read it the next time it's called. (Remember, scanf () always continues reading from the character that terminated its last call.)

When a value is read that does not match a value expected by scanf () (for example, typing in the character x when an integer is expected), scanf () does