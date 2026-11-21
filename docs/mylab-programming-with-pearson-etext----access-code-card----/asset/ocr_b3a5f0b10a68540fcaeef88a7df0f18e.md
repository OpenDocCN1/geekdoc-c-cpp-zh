# ## Pointer-Based Strings

A pointer-based string is a built-in array of characters ending with a null character ('\0'), which marks where the string terminates in memory. A string is accessed via a pointer to its first character. The sizeof a string literal is the length of the string including the terminating null character. Pointer-based strings are like built-in arrays—a built-in array name is also a pointer to its first element.

# ## String Literals as Initializers

A string literal may be used as an initializer in the declaration of either a built-in array of chars or a variable of type const char *. The declarations

```
```cpp
char color[] = "blue";
const char *colorPtr = "blue";
```
```

each initialize a variable to the string "blue". The first declaration creates a five-element built-in array color containing the characters 'b', 'l', 'u', 'e' and '\0'. The second declaration creates pointer variable colorPtr that points to the letter b in the string "blue" (which ends in '\0') somewhere in memory. String literals have static storage duration (they exist for the duration of the program) and may or may not be shared if the same string literal is referenced from multiple locations in a program.

**Error-Prevention Tip 8.6**
If you need to modify the contents of a string literal, store it in a built-in array of chars first.

# ## Character Constants as Initializers

The declaration char color[] = "blue"; could also be written

```
```cpp
char color[] = { 'b', 'l', 'u', 'e', '\0' };
```
```

which uses character constants in single quotes (') as initializers for each element of the built-in array. When declaring a built-in array of chars to contain a string, the built-in array must be large enough to store the string and its terminating null character. The compiler determines the size of the built-in array in the preceding declaration, based on the number of initializers in the initializer list.

**Common Programming Error 8.7**
Not allocating sufficient space in a built-in array of chars to store the null character that terminates a string is a logic error.

**Common Programming Error 8.8**
Creating or using a C string that does not contain a terminating null character can lead to logic errors.

**Error-Prevention Tip 8.7**
When storing a string of characters in a built-in array of chars, be sure that the built-in array is large enough to hold the largest string that will be stored. C++ allows strings of any length. If a string is longer than the built-in array of chars in which it is to be stored, characters beyond the end of the built-in array will overwrite data in memory following the built-in array, leading to logic errors and potential security breaches.