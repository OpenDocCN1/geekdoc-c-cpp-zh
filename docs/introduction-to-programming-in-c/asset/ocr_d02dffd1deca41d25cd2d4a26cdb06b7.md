the declarations and manipulations of other String objects, which are declared in the main function of the program.

```
String of object A contains
: String of object B contains
: Mary had a little lamb
String of object C contains
: and its fleece was white as snow.
String of object D contains
: Mary had a little lamb
String of object E contains
: and its fleece was white as snow.
String of object E now contains
: The Great White Whale
Press any key to continue
```

# 17.4 Example of Operator Overloads for Objects of a class Using null-terminated Strings

Four operations that are frequently performed on objects using null-terminated strings are: (1) to assign the contents of the string of one object to that of another object, (2) to concatenate the contents of the string of one object to that of another object, (3) to produce an assignable string object, which is the concatenation of the string of one object to that of another, and (4) to compare the string of one object with that of another. The first operation is typically handled by means of an operator= overload method, the second by an operator+= overload, the third by an operator+ overload, and the fourth by an operator== overload. There are many other string-handling operations that can be handled by means of operator overloads, and these are available in the standard <string> library. However, only these four operations will be discussed here to provide the student with an understanding of the requirements of this kind of programming.