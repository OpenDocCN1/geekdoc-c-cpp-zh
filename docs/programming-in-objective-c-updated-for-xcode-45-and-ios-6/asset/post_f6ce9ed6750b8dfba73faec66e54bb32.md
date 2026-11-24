
```c
return (sum);
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int arraySum (int *array, int n);
    int values[10] = { 3, 7, -9, 3, 6, -1, 7, 9, 1, -5 };

    NSLog (@"The sum is %i", arraySum (values, 10));
    [pool drain];
    return 0;
}
```

## Program 13.12 Output

The sum is 21

Inside the arraySum function, the integer pointer arraySum is defined and set pointing immediately after the last element of array. A for loop is then set up to sequence through the elements of array; then the value of ptr is set to point to the beginning of array when the loop is entered. Each time through the loop, the element of array that ptr points to is added into sum. The for loop then increments the value of ptr to set it to point to the next element in array. When ptr points past the end of array, the for loop is exited and the value of sum is returned to the caller.

## Is It an Array, or Is It a Pointer?

To pass an array to a function, you simply specify the name of the array, as you did previously with the call to the arraySum function. But we also mentioned in this section that to produce a pointer to an array, you need only specify the name of the array. This implies that in the call to the arraySum function, a pointer to the array values was passed to the function. This is precisely the case and explains why you can change the elements of an array from within a function.

But if a pointer to the array is passed to the function, why isn't the formal parameter inside the function declared to be a pointer? In other words, in the declaration of array in the arraySum function, why isn't this declaration used?

```
int *array;
```

Shouldn't all references to an array from within a function be made using pointer variables?

To answer these questions, we must first reiterate what we have already said about pointers and arrays. We mentioned that if valuesPtr points to the same type of element as contained in an array called values, the expression *(valuesPtr + 1) is equivalent to the expression values[1], assuming that valuesPtr has been set to point to the beginning of values. What follows from this is that you can also use the expression *(values + i) to reference the ith element of the array values—and, in general, if x is an array of any type, the expression x[i] can always be equally expressed in Objective-C as *(x + i). As you can see, pointers and arrays are intimately related in Objective-C, which is why you can declare array to be of type “array of ints” inside the arraySum function or to be of type “pointer to int.” Either declaration works fine in the preceding program—try it and see. If you will be using index numbers to reference the elements of an array, declare the corresponding formal parameter to be an array. This more correctly reflects the function’s use of the array. Similarly, if you will be using the argument as a pointer to the array, declare it to be of type pointer.

## Pointers to Character Strings

One of the most common applications of using a pointer to an array is as a pointer to a character string. The reasons are ones of notational convenience and efficiency. To show how easily you can use pointers to character strings, let’s write a function called copyString to copy one string into another. If you were writing this function using your normal array-indexing methods, you might code the function as follows:

```
void copyString (char to[], char from[])
{
    int i;

    for ( i = 0; from[i] != '\0'; ++i )
        to[i] = from[i];

    to[i] = '\0';
}
```

The for loop is exited before the null character is copied into the to array, thus explaining the need for the last statement in the function.

If you write copyString using pointers, you no longer need the index variable i. Program 13.13 shows a pointer version.

## Program 13.13

```
#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    for ( ; *from != '\0'; ++from, ++to )
        *to = *from;

    *to = '\0';
}
```

```
int main (int argc, char *argv[])
{
    NSAutoreleasePool *pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);
    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%s", string2);

    copyString (string2, "So is this.");
    NSLog (@"%s", string2);

    [pool drain];
    return 0;
}
```

## Program 13.13 Output

A string to be copied.
So is this.

The copyString function defines the two formal parameters, to and from, as character pointers and not as character arrays, as was done in the previous version of copyString. This reflects how the function will use these two variables.

A for loop is then entered (with no initial conditions) to copy the string from from points to into the string that to points to. Each time through the loop, the from and to pointers are each incremented by 1. This sets the from pointer pointing to the next character that is to be copied from the source string and sets the to pointer pointing to the location in the destination string where the next character is to be stored.

When the from pointer points to the null character, the for loop is exited. The function then places the null character at the end of the destination string.

In the main routine, the copyString function is called twice—the first time to copy the contents of string1 into string2, and the second time to copy the contents of the constant character string "So is this." into string2.

Note the use of the strings "A string to be copied." and "So is this." in the program.
These are not string objects, but C-style character strings, as distinguished by the fact that an @ character does not precede the string. The two types are not interchangeable. If a function expects an array of char as an argument, you may pass it either an array of type char or a literal C-style character string, but not a character string object.

## Constant Character Strings and Pointers

The fact that the call copyString (string2, "So is this."); works in the previous program implies that when a constant character string is passed as an argument to a function, that character string is actually passed to a pointer. Not only is this true in this case, but it can also be generalized by saying that whenever a constant character string is used in Objective-C, a pointer to that character string is produced.

This point might sound a bit confusing now, but, as we briefly noted in Chapter 4, constant character strings that we mention here are called C-style strings. These are not objects. As you know, a constant character string object is created by putting an @ sign in front of the string, as in @"This is okay." You can't substitute one for the other.

So if textPtr is declared to be a character pointer, as in

```
char *textPtr;
```

then the statement

```
textPtr = "A character string.";
```

assigns to textPtr a pointer to the constant character string "A character string." Be careful to make the distinction here between character pointers and character arrays because the type of assignment shown previously is not valid with a character array. For example, if text were defined instead to be an array of chars, with a statement such as

```
char text[80];
```

you could not write a statement such as this:

```
text = "This is not valid.";
```

The only time Objective-C lets you get away with performing this type of assignment to a character array is when initializing it.

```
char text[80] = "This is okay.";
```

Initializing the text array in this manner does not have the effect of storing a pointer to the character string "This is okay." inside text. Instead, the actual characters themselves are followed by a terminating null character, inside corresponding elements of the text array.

If text were a character pointer, initializing text with the statement

```
char *text = "This is okay.";
```

would assign to it a pointer to the character string "This is okay."

## The Increment and Decrement Operators Revisited

Up to this point, whenever you used the increment or decrement operator, that was the only operator that appeared in the expression. When you write the expression ++x, you
