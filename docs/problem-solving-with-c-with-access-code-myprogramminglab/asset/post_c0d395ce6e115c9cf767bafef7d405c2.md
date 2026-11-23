
## DISPLAY 8.1 Some Predefined C-String Functions in <cstring>

| Function | Description | Cautions |
|---|---|---|
| `strcpy(Target_String_Var, Src_String)` | Copies the C-string value `Src_String` into the C-string variable `Target_String_Var`. | Does not check to make sure `Target_String_Var` is large enough to hold the value `Src_String`. |
| `strncpy(Target_String_Var, Src_String, Limit)` | The same as the two-argument `strcpy` except that at most `Limit` characters are copied. | If `Limit` is chosen carefully, this is safer than the two-argument version of `strcpy`. Not implemented in all versions of C++. |
| `strcat(Target_String_Var, Src_String)` | Concatenates the C-string value `Src_String` onto the end of the C string in the C-string variable `Target_String_Var`. | Does not check to see that `Target_String_Var` is large enough to hold the result of the concatenation. |
| `strncat(Target_String_Var, Src_String, Limit)` | The same as the two-argument `strcat` except that at most `Limit` characters are appended. | If `Limit` is chosen carefully, this is safer than the two-argument version of `strcat`. Not implemented in all versions of C++. |
| `strlen(Src_String)` | Returns an integer equal to the length of `Src_String`. (The null character, `\0`, is not counted in the length.) | |
| `strcmp(String_1, String_2)` | Returns 0 if `String_1` and `String_2` are the same. Returns a value < 0 if `String_1` is less than `String_2`. Returns a value > 0 if `String_1` is greater than `String_2` (that is, returns a nonzero value if `String_1` and `String_2` are different.) The order is lexicographic. | If `String_1` equals `String_2`, this function returns 0, which converts to `false`. Note that this is the reverse of what you might expect it to return when the strings are equal. |
| `strncmp(String_1, String_2, Limit)` | The same as the two-argument `strcmp` except that at most `Limit` characters are compared. | If `Limit` is chosen carefully, this is safer than the two-argument version of `strcmp`. Not implemented in all versions of C++. |

Like the functions strcpy and strcmp, all the other functions in <cstring> also do not require the following or anything similar (although other parts of your program are likely to require it):

```
using namespace std;
```

We have already discussed strcpy and strcmp. The function strlen is easy to understand and use. For example, strlen("dobeo") returns 6 because there are six characters in "dobeo".

The function strcat is used to concatenate two C strings, that is, to form a longer string by placing the two shorter C strings end-to-end. The first argument must be a C-string variable. The second argument can be anything that evaluates to a C-string value, such as a quoted string. The result is placed in the C-string variable that is the first argument. For example, consider the following:

```
char string_var[20] = "The rain";
strcat(string_var, " in Spain");
```

This code will change the value of string_var to "The rainin Spain". As this example illustrates, you need to be careful to account for blanks when concatenating C strings.

If you look at the table in Display 8.1, you will see that safer, three-argument versions of the functions strcpy, strcat, and strcmp are available in many, but not all, versions of C++. Also, note that these three-argument versions are spelled with an added letter n: strncpy, strncat, and strncmp.

## C-String Arguments and Parameters

A C-string variable is an array, so a C-string parameter to a function is simply an array parameter.

As with any array parameter, whenever a function changes the value of a C-string parameter, it is safest to include an additional int parameter giving the declared size of the C-string variable.

On the other hand, if a function only uses the value in a C-string argument but does not change that value, then there is no need to include another parameter to give either the declared size of the C-string variable or the amount of the C-string variable array that is filled. The null character '\0' can be used to detect the end of the C-string value that is stored in the C-string variable.

## SELF-TEST EXERCISES

- 1. Which of the following declarations are equivalent?

  ```cpp
  char string_var[10] = "Hello";
  char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
  char string_var[10] = {'H', 'e', 'l', 'l', 'o', '\0'};
  char string_var[6] = "Hello";
  char string_var[] = "Hello";
  ```

- 2. What C string will be stored in singing_string after the following code is run?

  ```cpp
  char singing_string[20] = "DoBeDo";
  strcat(singing_string, " to you");
  ```

  Assume that the code is embedded in a complete and correct program and that an #include directive for <cstring> is in the program file.

- 3. What (if anything) is wrong with the following code?

  ```cpp
  char string_var[] = "Hello";
  strcat(string_var, " and Good-bye.");
  cout << string_var;
  ```

  Assume that the code is embedded in a complete file and that an #include directive for <cstring> is in the program file.

- 4. Suppose the function strlen (which returns the length of its string argument) was not already defined for you. Give a function definition for strlen. Note that strlen has only one argument, which is a C string. Do not add additional arguments; they are not needed.

- 5. What is the maximum length of a string that can be placed in the string variable declared by the following declaration? Explain.

  ```cpp
  char s[6];
  ```

- 6. How many characters are in each of the following character and string constants?

  - a. '\n'
  - b. '\n'
  - c. "Mary"
  - d. "M"
  - e. "Mary\n"

- 7. Since character strings are just arrays of char, why does the text caution you not to confuse the following declaration and initialization?

  ```
  char short_string[] = "abc";
  char short_string[] = { 'a', 'b', 'c' };
  ```

- 8. Given the following declaration and initialization of the string variable, write a loop to assign 'X' to all positions of this string variable, keeping the length the same.

  ```
  char our_string[15] = "Hi there!";
  ```

- 9. Given the declaration of a C-string variable, where SIZE is a defined constant:
  char our_string[SIZE];

  The C-string variable our_string has been assigned in code not shown here. For correct C-string variables, the following loop reassigns all positions of our_string the value 'X', leaving the length the same as before. Assume this code fragment is embedded in an otherwise complete and correct program. Answer the questions following this code fragment:

  ```
  int index = 0;
  while (our_string[index] != '\0')
  {
      our_string[index] = 'X';
      index++;
  }
  ```

  - a. Explain how this code can destroy the contents of memory beyond the end of the array.
  - b. Modify this loop to protect against inadvertently changing memory beyond the end of the array.

- 10. Write code using a library function to copy the string constant "Hello" into the string variable declared below. Be sure to include the necessary header file to get the declaration of the function you use.

  ```
  char a_string[10];
  ```

- 11. What string will be output when this code is run? (Assume, as always, that this code is embedded in a complete, correct program.)

  ```
  char song[10] = "I did it ";
  char franks_song[20];
  strcpy( franks_song, song );
  strcat( franks_song, "my way!" );
  cout << franks_song << endl;
  ```

- 12. What is the problem (if any) with this code?

  ```
  char a_string[20] = "How are you ? ";
  strcat(a_string, "Good, I hope.");
  ```

## C-String Input and Output

C strings can be output using the insertion operator <<. In fact, we have already been doing so with quoted strings. You can use a C-string variable in the same way, for example,

```
cout << news << "Wow.\n";
```

where news is a C-string variable.

It is possible to fill a C-string variable using the input operator >>, but there is one thing to keep in mind. As for all other types of data, all whitespace (blanks, tabs, and line breaks) are skipped when C strings are read this way. Moreover, each reading of input stops at the next space or line break. For example, consider the following code:

```
char a[80], b[80];
cout << "Enter some input:\n";
cin >> a >> b;
cout << a << b << " END OF OUTPUT\n";
```

When embedded in a complete program, this code produces a dialogue like the following:

```
Enter some input:
Do be do to you!
Dobe END OF OUTPUT
```

The C-string variables a and b each receive only one word of the input: a receives the C-string value "Do" because the input character following Do is a blank; b receives "be" because the input character following be is a blank.

If you want your program to read an entire line of input, you can use the extraction operator >> to read the line one word at a time. This can be tedious and it still will not read the blanks in the line. There is an easy way to read an entire line of input and place the resulting C string into a C-string variable: Just use the predefined member function getline, which is a member function of every input stream (such as cin or a file input stream). The function getline has two arguments. The first argument is a C-string variable to receive the input and the second is an integer that typically is the declared size of the C-string variable. The second argument tells the maximum number of array elements in the C-string variable that getline will be allowed to fill with characters. For example, consider the following code:

```
char a[80];
cout << "Enter some input:\n";
cin.getline(a, 80);
cout << a << " END OF OUTPUT\n";
```

When embedded in a complete program, this code produces a dialogue like the following:
