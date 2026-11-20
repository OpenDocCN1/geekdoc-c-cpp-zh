If you're using other classes in the java.util package, you can import the entire package by coding the import statement like this:

```
import java.util.*;
```

# Declaring and creating a Scanner object

Before you can use the Scanner class to read input from the console, you must declare a Scanner variable and create an instance of the Scanner class. I recommend that you create the Scanner variable as a class variable and create the Scanner object in the class variable initializer, as shown in line 6 of Listing 2-3:

```
static Scanner sc = new Scanner(System.in);
```

That way, you can use the sc variable in any method in the class.

To create a Scanner object, you use the new keyword followed by a call to the Scanner class constructor. Note that the Scanner class requires a parameter that indicates the input stream that the input comes from. You can use System.in here to specify standard keyboard console input.

# Getting input

To read an input value from the user, you can use one of the methods of the Scanner class that are listed in Table 2-6. As you can see, the primitive data type has a separate method.

| Table 2-6 | Scanner Class Methods That Get Input Values |
| :--- | :--- |
| Method | Explanation |
| boolean nextBoolean() | Reads a boolean value from the user. |
| byte nextByte() | Reads a byte value from the user. |
| double nextDouble() | Reads a double value from the user. |
| float nextFloat() | Reads a float value from the user. |
| int nextInt() | Reads an int value from the user. |
| String nextLine() | Reads a String value from the user. |
| long nextLong() | Reads a long value from the user. |
| short nextShort() | Reads a short value from the user. |