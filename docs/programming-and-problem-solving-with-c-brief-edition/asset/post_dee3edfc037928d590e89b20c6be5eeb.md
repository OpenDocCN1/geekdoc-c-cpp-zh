
The value of i at loop exit is returned by the function. If the array being examined is

![](img/2f70687b46b1c97cd2f65c31b526af4b_770_0.png)

then i equals 2 at loop exit. The string length is therefore 2.

The argument to the StrLength function can be a C string variable, as in the function call

```
cout << StrLength(myStr);
```

or it can be a string constant:

```
cout << StrLength("Hello");
```

In the first case, the base address of the myStr array is sent to the function, as we discussed in Chapter 11. In the second case, a base address is also sent to the function—the base address of the unnamed array that the compiler has set aside for the string constant.

There is one more thing we should say about our StrLength function. A C++ programmer would not actually write this function. The standard library supplies several string-processing functions, one of which is named strlen and does exactly what our StrLength function does. Later in this appendix, we look at strlen and other library functions.

## H.1 Initializing C Strings

In Chapter 11, we showed how to initialize an array in its declaration by specifying a list of initial values within braces, like this:

```
int delta[5] = {25, -3, 7, 13, 4};
```

To initialize a C string variable in its declaration, you could use the same technique:

```
char message[8] = {'W', 'h', 'o', 'o', 'p', 's', '!', '\0'};
```

However, C++ allows a more convenient way to initialize a C string. You can simply initialize the array by using a string constant:

```
char message[8] = "Whoops!";
```

This shorthand notation is unique to C strings because there is no other kind of array for which there are aggregate constants.

We said in Chapter 12 that you can omit the size of an array when you initialize it in its declaration (in which case, the compiler determines its size). This feature is often used with C strings because it keeps you from having to count the number of characters. For example,

```
char promptMsg[] = "Enter a positive number:"; // Size is 25
char errMsg[] = "Value must be positive."; // Size is 24
```

Be very careful about one thing: C++ treats initialization (in a declaration) and assignment (in an assignment statement) as two distinct operations. Different rules apply. Remember that array initialization is legal, but aggregate array assignment is not.

```
char myStr[20] = "Hello"; // OK
myStr = "Howdy"; // Not allowed
```

## H.2 C String Input and Output

In Chapter 11, we emphasized that C++ does not provide aggregate operations on arrays. There is no aggregate assignment, aggregate comparison, or aggregate arithmetic on arrays. We also said that aggregate input/output of arrays is not possible, with one exception. C strings are that exception. Let's look first at output.

To output the contents of an array that is *not* a C string, you aren't allowed to do this:

```
int alpha[100];
:
cout << alpha; // Not allowed
```

Instead, you must write a loop and print the array elements one at a time. However, aggregate output of a null-terminated char array (that is, a C string) is valid. The C string can be a constant:

```
cout << "Results are:";
```

or it can be a variable:

```
char msg[8] = "Welcome";
:
cout << msg;
```

In both cases, the insertion operator (<<) outputs each character in the array until the null character is found. It is up to you to double-check that the terminating null character is present in the array. If not, the << operator will march through the array and into the rest of memory, printing out bytes until—just by chance—it encounters a byte whose integer value is 0.

To input C strings, we have several options. The first is to use the extraction operator (>>), which behaves exactly the same as with string class objects. When reading input characters into a C string variable, the >> operator skips leading whitespace characters and then reads successive characters into the array, stopping at the first trailing whitespace character (which is not consumed, but remains as the first character waiting in the input stream). The >> operator also takes care of adding the null character to the end of the string. For example, assume we have the following code:

```
char firstName[31]; // Room for 30 characters plus '\0'
char lastName[31];
cin >> firstName >> lastName;
```

If the input stream initially looks like this (where 0 denotes a blank):

```
00JohnSmith00025
```

then our input statement stores 'J', 'o', 'h', 'n', and '\0' into firstName[0] through firstName[4]; stores 'S', 'm', 'i', 't', 'h', 'b', and '\0' into lastName[0] through lastName[5]; and leaves the input stream as

```
00025
```

The >> operator, however, has two potential drawbacks.

- If the array isn't large enough to hold the sequence of input characters (and the '\0'), the >> operator will continue to store characters into memory past the end of the array.
- The >> operator cannot be used to input a string that has blanks within it. (It stops reading as soon as it encounters the first whitespace character.)

To cope with these limitations, we can use a variation of the get function, a member of the istream class. We have used the get function to input a single character, even if it is a whitespace character:

```
cin.get( inputChar );
```

The get function also can be used to input C strings, in which case the function call requires two arguments. The first is the array name and the second is an int expression.

```
cin.get( myStr, charCount + 1 );
```

The get function does not skip leading whitespace characters and continues until it either has read charCount characters or it reaches the newline character '\n', whichever comes first. It then appends the null character to the end of the string. With the statements

```
char oneLine[ 81 ]; // Room for 80 characters plus '\0'
cin.get( oneLine, 81 );
```

The get function reads and stores an entire input line (to a maximum of 80 characters), embedded blanks and all. If the line has fewer than 80 characters, reading stops at '\n' but does not consume it. The newline character is now the first one waiting in the input stream. To read two consecutive lines worth of strings, it is necessary to consume the newline character:

```
char dummy;
cin.get( string1, 81 );
cin.get( dummy ); // Consume newline before next "get"
cin.get( string2, 81 );
```

The first function call reads characters up to, but not including, the `'\n'`. If the input of `dummy` were omitted, then the input of `string2` would read `no` characters because `'\n'` would immediately be the first character waiting in the stream.

Finally, the `ignore` function can be useful in conjunction with the `get` function. The statement

```
cin.ignore(200, '\n');
```

says to skip at most 200 input characters but stop if a newline was read. (The newline character is consumed by this function.) If a program inputs a long string from the user but only wants to retain the first four characters of the response, here is a way to do it:

```
char response[5];    // Room for 4 characters plus '\0'
cin.get(response, 5);   // Input at most 4 characters
cin.ignore(100, '\n');  // Skip remaining chars up to and including '\n'
```

The value 100 in the last statement is arbitrary. Any "large enough" number will do. Here is a table that summarizes the differences between the `>>` operator and the `get` function when reading C strings:

| Statement | Skips Leading Whitespace? | Stops Reading When? |
| :--- | :--- | :--- |
| `cin >> inputStr;` | Yes | At the first trailing whitespace character (which is not consumed) |
| `cin.get(inputStr, 21);` | No | When either 20 characters are read or `'\n'` is encountered (which is not consumed) |

Certain library functions and member functions of system-supplied classes require C strings as arguments. An example is the `ifstream` class member function named `open`. To open a file, we pass the name of the file as a C string, either a constant or a variable:

```
ifstream file1;
ifstream file2;
char fileName[51];    // Max. 50 characters plus '\0'
```

```
file1.open("students.dat");  // Read at most 50 characters
cin.getline(fileName, 51);    // Skip rest of input line
cin.ignore(100, '\n');
file2.open(fileName);
```

If our file name is contained in a `string` class object, we still can use the `open` function, provided we use the `string` class member function named `c_str` to convert the string to a C string:

```
ifstream inFile;
string fileName;
cin >> fileName;
inFile.open(fileName.c_str());
```

Comparing these two code segments, you can observe a major advantage of the `string` class over C strings: A string in a `string` class object has unbounded length, whereas the length of a C string is bounded by the array size, which is fixed at compile time.
