
first increments textPtr and then fetches the character it points to, whereas the expression
*(textPtr++)
fetches the character that textPtr points to before its value is incremented. In either case, the
parentheses are not required because the * and ++ operators have equal precedence but associate
from right to left.

Let's go back to the copyString function from [Program 13.16] and rewrite it to incorporate the
increment operations directly into the assignment statement.

Because the to and from pointers are incremented each time after the assignment statement inside
the for loop is executed, they should be incorporated into the assignment statement as post-increment
operations. The revised for loop of [Program 13.16] then becomes this:

```
for ( ; *from != '\0'; )
   *to++ = *from++;
```

Execution of the assignment statement inside the loop would proceed as follows. The character that
from points to would be retrieved, and then from would be incremented to point to the next
character in the source string. The referenced character would be stored inside the location that to
points to; then to would be incremented to point to the next location in the destination string.

The previous for statement hardly seems worthwhile because it has no initial expression and no
looping expression. In fact, the logic is better served when expressed in the form of a while loop, as
done in [Program 13.17], which presents the new version of the copyString function. The while
loop uses the fact that the null character is equal to the value 0, as experienced Objective-C
programmers commonly do.

## Program 13.17

[Click here to view code image]

```
// Function to copy one string to another
// pointer version 2

#import <Foundation/Foundation.h>
void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;

    *to = '\0';
}

int main (int argc, char * argv[])
{
    @autoreleasepool {
        void copyString (char *to, char *from);
        char string1[] = "A string to be copied.";
        char string2[50];

        copyString (string2, string1);
        NSLog (@"%s", string2);

        copyString (string2, "So is this.");
        NSLog (@"%s", string2);
    }
    return 0;
}
```

## Program 13.17 Output

```
A string to be copied.
So is this.
```

## Operations on Pointers

As you have seen in this chapter, you can add or subtract integer values from pointers. Furthermore, you can compare two pointers to see whether they are equal or whether one pointer is less than or greater than another pointer. The only other operation permitted on pointers is the subtraction of two pointers of the same type. The result of subtracting two pointers in Objective-C is the number of elements contained between the two pointers. Thus, if a points to an array of elements of any type and b points to another element somewhere further along in the same array, the expression b - a represents the number of elements between these two pointers. For example, if p points to some element in an array x, the statement

```
n = p - x;
```

assigns to the variable n (assumed here to be an integer variable) the index number of the element inside x that p points to. Therefore, if p had been set pointing to the 100th element in x by a statement such as

```
p = &x[99];
```

the value of n after the previous subtraction was performed would be 99.

## Pointers to Functions

Of a slightly more advanced nature, but presented here for the sake of completeness, is the notion of a pointer to a function. When working with pointers to functions, the Objective-C compiler needs to know not only that the pointer variable points to a function, but also the type of value returned by that function, as well as the number and types of its arguments. To declare a variable, fnPtr, to be of type “pointer to function that returns an int and that takes no arguments,” you write this declaration:

```
int (*fnPtr) (void);
```

The parentheses around *fnPtr are required; otherwise, the Objective-C compiler treats the preceding statement as the declaration of a function called fnPtr that returns a pointer to an int (because the function call operator () has higher precedence than the pointer indirection operator *).

To set your function pointer to point to a specific function, you simply assign the name of the function to it. Therefore, if lookup were a function that returned an int and that took no arguments, the statement

```
fnPtr = lookup;
```

would store a pointer to this function inside the function pointer variable fnPtr. Writing a function name without a subsequent set of parentheses is treated in an analogous way to writing an array name without a subscript. The Objective-C compiler automatically produces a pointer to the specified function. An ampersand is permitted in front of the function name, but it's not required.

If the lookup function has not been previously defined in the program, you must declare the function before the previous assignment can be made. A statement such as

```
int lookup (void);
```

would be needed before a pointer to this function could be assigned to the variable fnPtr.

You can call the function indirectly referenced through a pointer variable by applying the function call operator to the pointer, listing any arguments to the function inside the parentheses. For example

```
entry = fnPtr ();
```

calls the function that fnPtr points to, storing the returned value inside the variable entry.

One common application for pointers to functions is passing them as arguments to other functions. The Standard Library uses this in the function qsort, which performs a quick sort on an array of data elements. This function takes as one of its arguments a pointer to a function that is called whenever qsort needs to compare two elements in the array being sorted. In this manner, qsort can be used to sort arrays of any type because the actual comparison of any two elements in the array is made by a user-supplied function, not by the qsort function itself.

In the Foundation framework, some methods take a function pointer as an argument. For example, the method sortUsingFunction:context: is defined in the NSMutableArray class and calls the specified function whenever two elements in an array to be sorted need to be compared.

Another common application for function pointers is to create dispatch tables. You can't store functions themselves inside the elements of an array. However, you can store function pointers inside an array. Given this, you can create tables that contain pointers to functions to be called. For example, you might create a table for processing different commands that a user will enter. Each entry in the table could contain both the command name and a pointer to a function to call to process that particular command. Now, whenever the user entered a command, you could look up the command inside the table and invoke the corresponding function to handle it.

## Pointers and Memory Addresses

Before we end this discussion of pointers in Objective-C, we should point out the details of how they are actually implemented. A computer's memory can be conceptualized as a sequential collection of storage cells. Each cell of the computer's memory has a number, called an address, associated with it. Typically, the first address of a computer's memory is numbered 0. On most computer systems, a cell is 1 byte.

The computer uses memory to store the instructions of your computer program and to store the values of the variables associated with a program. So if you declare a variable called count to be of type int, the system assigns locations in memory to hold the value of count while the program is executing. For example, this location might be at address 1000FF16 inside the computer's memory.

Luckily, you don't need to concern yourself with the particular memory addresses assigned to variables; the system automatically handles them. However, the knowledge that each variable is associated with a unique memory address will help you understand the way pointers operate.

Whenever you apply the address operator to a variable in Objective-C, the value generated is the
