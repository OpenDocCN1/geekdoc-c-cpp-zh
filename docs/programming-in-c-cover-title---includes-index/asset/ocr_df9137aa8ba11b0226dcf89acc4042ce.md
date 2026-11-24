The general form of a string variable or a character array declaration is: `<s_class_spec><type_qualifier><type_modifier>char identifier[size_specifier]<=initialization_list OR string literal>;`

The important points about string variable declarations are as follows:

+   1. The terms enclosed within angular brackets (i.e. <>) are optional and might not be present in a declaration statement. The terms shown in **bold** are the mandatory parts of a string variable declaration.
+   2. Since a string variable is a character array, all the syntactic rules discussed in Chapter 4 for declaring arrays are applicable for declaring string variables as well.
+   3. The size specification is optional if a string variable is explicitly initialized.
+   4. The size variable or character array can be initialized in two different ways:
+      a. By using string literal constant: In the declaration statement `char str[6]="Hello";` the character array or string variable str is initialized with a string literal constant "Hello". It will be stored in the memory as shown in Figure 6.2.
+      b. By using initialization list: The alternate way to initialize a character array is by using a list of character initializers. The declaration statement `char str[6]={'H','e','l','l','o','\0'};` initializes the locations of the character array str with character initializers. The character array str will be stored in the memory in the same way as shown in Figure 6.2.

`char str[6]="Hello"; or char str[6]={'H','e','l','l','o','\0'};`

| str | H | e | l | l | o | \0 |
| --- | --- | --- | --- | --- | --- | --- |
| | 2000 | 2001 | 2002 | 2003 | 2004 | 2005 |

![](bbox=[0.07, 0.54, 0.7, 0.56])

> When a character array is initialized with a list of character initializers, the terminating null character is to be explicitly placed but when it is initialized with a string literal constant, the terminating null character is automatically placed (if the size of the character array is one more than the length of the string literal constant).

> Forward Reference: Storage class specifier (Chapter 7).

# 6.4 Reading Strings from the Keyboard

The user can enter strings and store them in character arrays at the run time in a similar manner as the string literal constants can be stored in the character arrays at the compile time. The methods that can be used to read strings from the user at the run time are as follows:

+   1. Using scanf function: The scanf function with %s format specification can be used to read a string from the user and store it in a character array. The code snippet in Program 6-6 illustrates the use of the scanf function to read a string from the user.