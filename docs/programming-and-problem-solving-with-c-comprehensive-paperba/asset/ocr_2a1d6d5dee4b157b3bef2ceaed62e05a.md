stream). The >> operator also takes care of adding the null character to the end of the string. For example, assume we have the following code:

```
```cpp
char firstName[ 31 ]; // Room for 30 characters plus '\0'
char lastName[ 31 ];
cin >> firstName >> lastName;
```
```

If the input stream initially looks like this (where 0 denotes a blank):

```
```
00JohnSmith00025
```
```

then our input statement stores 'J', 'o', 'h', 'n', and '\0' into firstName[ 0 ] through firstName[ 4 ]; stores 'S', 'm', 'i', 't', 'h', and '\0' into lastName[ 0 ] through lastName[ 5 ]; and leaves the input stream as

```
```
00025
```
```

The >> operator, however, has two potential drawbacks.

+   1. If the array isn't large enough to hold the sequence of input characters (and the '\0'), the >> operator will continue to store characters into memory past the end of the array.
+   2. The >> operator cannot be used to input a string that has blanks within it. (It stops reading as soon as it encounters the first whitespace character.)

To cope with these limitations, we can use a variation of the get function, a member of the istream class. We have used the get function to input a single character, even if it is a whitespace character:

```
```cpp
cin.get( inputChar );
```
```

The get function also can be used to input C strings, in which case the function call requires two arguments. The first is the array name and the second is an int expression.

```
```cpp
cin.get( myStr, charCount + 1 );
```
```

The get function does not skip leading whitespace characters and continues until it either has read charCount characters or it reaches the newline character '\n', whichever comes first. It then appends the null character to the end of the string. With the statements

```
```cpp
char oneLine[ 81 ]; // Room for 80 characters plus '\0'
cin.get( oneLine, 81 );
```
```

the get function reads and stores an entire input line (to a maximum of 80 characters), embedded blanks and all. If the line has fewer than 80 characters, reading stops at '\n' but does not consume it. The newline character is now the first one waiting in the input stream. To read two consecutive lines worth of strings, it is necessary to consume the newline character:

```
```cpp
char dummy;
cin.get( string1, 81 );
cin.get( dummy ); // Consume newline before next "get"
cin.get( string2, 81 );
```
```