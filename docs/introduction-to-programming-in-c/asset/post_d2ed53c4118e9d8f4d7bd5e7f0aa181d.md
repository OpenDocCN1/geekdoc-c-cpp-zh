
the expression char* means that the following variable, a, is a pointer variable that points to a field which contains the null-terminated string

Hello, World!\0

The pointer variable a is given a value which is the address in the program of the string Hello, World!. The location where the string resides is not given a name. However, the variable a has as its initial value the address of the first byte of the string. This means that the program can access the contents of the string only by using the address that is stored in the variable a. So you can understand that the address which is contained in the variable a is not like the name of an array, which is an address constant and which cannot be modified during a run of the program. It will always indicate the starting position of the first element of the array for the entire life of the program. When an address is contained in a pointer variable, the contents of that address can be modified.

Once the above declaration of the variable a has been made, the address that is stored in the variable can be modified. For example, the contents of that variable can be incremented, i.e., ++a; and after the increment has been executed, the variable points to the letter e in the string. However, if we update the pointer in this way, we have shortened the effective length of the string by one byte position. This is because the pointer no longer considers the string to start with the byte which is occupied by the letter H, but that it starts with the letter e. In this way, a pointer to a character string looks forward into the string toward the null-terminator character, but it does not look back to preceding characters, which may or may not have been part of the string at some previous time in the program's run.

If we need to manipulate a pointer to a string, we should never manipulate the value of the original pointer. Instead, we declare another pointer variable, i.e., b, and afterwards we assign the pointer value in the variable a to the variable b, as shown below.

```
char* b;
b = a;
```

Now, the value of the pointer in variable b can be modified without losing track of the pointer to the beginning of the string, which continues to be stored in variable a, as shown in Figure 6.1.

## Advancing Into a Character Array Which Holds a null-terminated Character String

```
char X [24] = "Mary had a little lamb.";
char *Y;
Y = X; // Assign value of constant X to pointer variable Y
++Y; // Note: length of stride is one character

Y now contains the address of the next character of the array

M a r y   h a d   a   l i t t l e   l a m b . \0

X points to start of character array
```

Figure 6.1

When the pointer variable b is declared, there is no string associated with it. However, the variable b is expected to behave as a pointer to a string. So the compiler produces a minimal string, which consists of only a null-terminator character, and assigns the address of the byte occupied by that null-terminator to the variable b as its initial value.

If we need to display the contents of this string, this can be done in a while or for loop by advancing the pointer value which is maintained in the variable b. The following for loop displays the value of each character as it advances the pointer along the string one character at a time. The values will be displayed on successive lines.

```
for ( ; *b != '\0'; ++b)
    cout << *b << endl;
```

After we have finished this task, be aware that the pointer variable b no longer points to the beginning of the string. It now points to the null-terminator of the string. In order for it to point to the beginning of the string again, the program must refresh it by reassigning the pointer value from variable a, as was done above, i.e., b = a;

On the other hand, if we need to have the contents of the string displayed across a single line of our monitor, this can be done with the following cout statement, where we merely use the name of a valid pointer to the string as an operand.

```
cout << a << endl;
```

The null-terminator value only applies to the contents of a string. It does not apply to the contents of the pointer variable. If we need to modify the value of the pointer variable b to contain a zero value, we do so by assigning the value NULL to it, as follows:

```
b = NULL;
```

The keyword NULL represents the kind of zero value which can be assigned to a pointer variable. Also, if a pointer variable is to be tested for a zero value, the conditional clause should be specified as follows:

```
( b == NULL )
```

The basic conditional clause is written out fully so that the conditional expression will be transportable. Note that the abbreviated form of the conditional expression is not used here with pointer variables because the abbreviated form is not interpreted properly by many C++ compilers.

You will also notice that no procedures have been demonstrated for updating strings which are declared in the source program as values associated with variables which are pointers to char. There are many operations which can be used to modify these strings. However, it is potentially dangerous to update strings that are declared in this way because they can be used inadvertently so that the program either loses track of how much space is available in the string, or they can run past the end of a string and corrupt the data space which lies beyond the null-terminator of the string.

### 6.3.2 Character Arrays as Containers of null-terminated Strings

Arrays of characters can also be made to serve as containers for null-terminated character strings. The data in this character array is not doing double duty as a character string because it does not contain a null-terminator. However, the following character array contains a null-terminator represented by the metacharacter '\0', so it can also be construed to contain a character string composed of the letters a, b, and c and the null-terminator.

```
char c[4] = {'a', 'b', 'c', '\0'};
```

The array c could have also been initialized using a quoted string as shown below, which would cause the C++ compiler to produce exactly the same effect.

```
char c[4] = "abc";
```

Also, when the value string is provided, the size of the character array does not have to be provided because it is implied by the length of the string. Thus, the following declaration will declare the character array c to have four elements and to contain the same character values as the two previous declarations of the array.

```
char c[] = "abc";
```

Observe that the name c specifies the address of the initial location of the character array known as c. As such, it has a fixed place in its program's run-unit. In other words, the name c represents a constant address in its program's address space, and it is a special type of symbolic constant which is known as an address constant. As an address constant, it can be assigned to an address variable. For example, if the variable e is defined as a pointer to char, then the address constant c can be assigned to it.

```
char* e;
e = c;
```

However, nothing can be assigned to the address constant c. If you attempt to make such an assignment in a program, the compiler will give you an error message that says Invalid lvalue assign. If you encounter this message in one of your first few programs, it is a difficult one to figure out. Basically, the message means that the value to the left of the equal-sign is not allowed to receive an assigned value.

Subsequently the string pointed to by the variable e can be manipulated by the rules of string processing as long as the specific programmed procedures respect the fact that the string is composed of at most three non-null characters followed by a null-terminator character. In Chapter 8, "Operator Precedence," we will discuss how to use the new operator to acquire dynamic memory on the program's Heap in order to have more flexibility in managing character string data.

The following program shows the usage of a pointer to a string, as well as of an array of integers that is used to count the number of each type of character in the string. Observe that the counts of all of the characters is kept in an array named charact, consisting of 128 ints. The array elements do not actually retain the counts of the individual characters as such. Instead, they retain the counts of the occurrences of the positions of the characters in the ASCII collating sequence. For instance, the first letter in the literal string being counted, the letter M has an internal ASCII collating value of 77 (decimal). So inside the while loop, the letter M is accessed by the expression *c at position 0 in the string. The output from this expression is then understood as being at position 77 in the collating sequence, and it is used as an index to access the position 77 in the array charact and to increment it. Thereafter, the pointer variable c is incremented to advance to the next letter in the string, namely a.
