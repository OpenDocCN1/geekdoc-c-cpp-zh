```
System.out.printf(
    "boolean = %s%n", String.valueOf(booleanValue));
System.out.printf(
    "char = %s%n", String.valueOf(characterValue));
System.out.printf("int = %s%n", String.valueOf(integerValue));
System.out.printf("long = %s%n", String.valueOf(longValue));
System.out.printf("float = %s%n", String.valueOf(floatValue));
System.out.printf(
    "double = %s%n", String.valueOf(doubleValue));
System.out.printf("object = %s",
    String.valueOf(objectRef));
}
```

```
char array = abcdef
part of char array = def
boolean = true
char = Z
int = 7
long = 10000000000
float = 2.5
double = 33.333
object = hello
```

**Fig. 14.9 | String valueOf methods. (Part 2 of 2.)**

The expression `String.valueOf(charArray)` at line 16 uses the character array charArray to create a new String object. The expression `String.valueOf(charArray, 3, 3)` at line 18 uses a portion of the character array charArray to create a new String object. The second argument specifies the starting index from which the characters are used. The third argument specifies the number of characters to be used.

There are seven other versions of method valueOf, which take arguments of type boolean, char, int, long, float, double and Object, respectively. These are demonstrated in lines 19–28. The version of valueOf that takes an Object as an argument can do so because all Objects can be converted to Strings with method toString.

[Note: Lines 10-11 use literal values 10000000000 and 2.5f as the initial values of long valueOf and float valueOf literal valueOf, respectively. By default, Java treats integer literals as type int and floating-point literals as type double. Appending the letter L to the literal 10000000000 and appending the letter f to the literal 2.5 indicates to the compiler that 10000000000 should be treated as a long and 2.5 as a float. An uppercase L or lowercase l can be used to denote a variable of type long and an uppercase F or lowercase f can be used to denote a variable of type float.]

# ## 14.4 Class StringBuilder

We now discuss the features of class StringBuilder for creating and manipulating dynamic string information—that is, modifiable strings. Every StringBuilder is capable of storing a number of characters specified by its capacity. If a StringBuilder’s capacity is exceeded, the capacity expands to accommodate the additional characters.