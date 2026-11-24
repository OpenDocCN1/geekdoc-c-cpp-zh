
know that this adds 1 to the value of the variable x. And as you have just seen, if x is a pointer to an array, this sets x to point to the next element of the array.

You can use the increment and decrement operators in expressions where other operators also appear. In such cases, it becomes important to know more precisely how these operators work.

Whenever you used the increment and decrement operators, you always placed them before the variables that were being incremented or decremented. So to increment a variable i, you simply wrote the following

```
++i;
```

You can also place the increment operator after the variable, like so:

```
i++;
```

Both expressions are valid, and both achieve the same result—incrementing the value of i. In the first case, where the ++ is placed before its operand, the increment operation is more precisely identified as a pre-increment. In the second case, where the ++ is placed after its operand, the operation is identified as a post-increment.

The same discussion applies to the decrement operator. So the statement

```
--i;
```

technically performs a pre-decrement of i, whereas the statement

```
i--;
```

performs a post-decrement of i. Both have the same net result of subtracting 1 from the value of i.

When the increment and decrement operators are used in more complex expressions, the distinction between the pre- and post- nature of these operators is realized.

Suppose that you have two integers, called i and j. If you set the value of i to 0 and then write the statement

```
j = ++i;
```

the value assigned to j is 1—not 0, as you might expect. In the case of the pre-increment operator, the variable is incremented before its value is used in an expression. Therefore, in the previous expression, the value of i is first incremented from 0 to 1 and then its value is assigned to j, as if the following two statements had been written instead:

```
++i;
j = i;
```

If you use the post-increment operator in the statement

```
j = i++;
```

## 298 Chapter 13 Underlying C Language Features

i is incremented after its value has been assigned to j. So if i were 0 before the previous statement were executed, 0 would be assigned to j and then i would be incremented by 1, as if these statements were used instead:

```
j = i;
++i;
```

As another example, if i is equal to 1, the statement

```
x = a[--i];
```

has the effect of assigning the value of a[0] to x because the variable i is decremented before its value is used to index into a. The statement

```
x = a[i--];
```

used instead assigns the value of a[1] to x because i would be decremented after its value was used to index into a.

As a third example of the distinction between the pre- and post- increment and decrement operators, the function call

```
NSLog (@"%i", ++i);
```

increments i and then sends its value to the NSLog function, whereas the call

```
NSLog (@"%i", i++);
```

increments i after its value has been sent to the function. So if i were equal to 100, the first NSLog call would display 101 at the terminal, whereas the second NSLog call would display 100. In either case, the value of i would be equal to 101 after the statement had been executed.

As a final example on this topic before we present a program, if textPtr is a character pointer, the expression

```
*(++textPtr)
```

first increments textPtr and then fetches the character it points to, whereas the expression

```
*(textPtr++)
```

fetches the character that textPtr points to before its value is incremented. In either case, the parentheses are not required because the * and ++ operators have equal precedence but associate from right to left.

Let's go back to the copyString function from Program 13.13 and rewrite it to incorporate the increment operators directly into the assignment statement.

Because the to and from pointers are incremented each time after the assignment statement inside the for loop is executed, they should be incorporated into the assignment statement as post-increment operations. The revised for loop of Program 13.13 then becomes this:

```
for ( ; *from != '\0' )
    *to++ = *from++;
```

Execution of the assignment statement inside the loop would proceed as follows. The character that from points to would be retrieved, and then from would be incremented to point to the next character in the source string. The referenced character would be stored inside the location that to points to, then to would be incremented to point to the next location in the destination string.

The previous for statement hardly seems worthwhile because it has no initialization expression and no looping expression. In fact, the logic would be better served when expressed in the form of a while loop. This has been done in Program 13.14, which presents the new version of the copyString function. The while loop uses the fact that the null character is equal to the value 0, as experienced Objective-C programmers commonly do.

## Program 13.14

```
// Function to copy one string to another
// pointer version 2
//

#import <Foundation/Foundation.h>

void copyString (char *to, char *from)
{
    while ( *from )
        *to++ = *from++;

    *to = '\0';
}

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    void copyString (char *to, char *from);

    char string1[] = "A string to be copied.";
    char string2[50];

    copyString (string2, string1);
    NSLog (@"%@", string2);

    copyString (string2, "So is this.");
    NSLog (@"%@", string2);

    [pool drain];
    return 0;
}
```

## Program 13.14 Output

A string to be copied.
So is this.

## Operations on Pointers

As you have seen in this chapter, you can add or subtract integer values from pointers. Furthermore, you can compare two pointers to see whether they are equal or whether one pointer is less than or greater than another pointer. The only other operation permitted on pointers is the subtraction of two pointers of the same type. The result of subtracting two pointers in Objective-C is the number of elements contained between the two pointers. Thus, if a points to an array of elements of any type and b points to another element somewhere further along in the same array, the expression b - a represents the number of elements between these two pointers. For example, if p points to some element in an array x, the statement

```
n = p - x;
```

assigns to the variable n (assumed here to be an integer variable) the index number of the element inside x that p points to. Therefore, if p had been set pointing to the 100th element in x by a statement such as

```
p = x[199];
```

the value of n after the previous subtraction was performed would be 99.

## Pointers to Functions

Of a slightly more advanced nature, but presented here for the sake of completeness, is the notion of a pointer to a function. When working with pointers to functions, the Objective-C compiler needs to know not only that the pointer variable points to a function, but also the type of value returned by that function, as well as the number and types of its arguments. To declare a variable, fnPtr, to be of type “pointer to function that returns an int and that takes no arguments,” you would write this declaration:

```
int (*fnPtr) (void);
```

The parentheses around *fnPtr are required; otherwise, the Objective-C compiler treats the preceding statement as the declaration of a function called fnPtr that returns a pointer to an int (because the function call operator () has higher precedence than the pointer indirection operator *).

To set your function pointer to point to a specific function, you simply assign the name of the function to it. Therefore, if lookup were a function that returned an int and that took no arguments, the statement

```
fnPtr = lookup;
```

would store a pointer to this function inside the function pointer variable fnPtr. Writing a function name without a subsequent set of parentheses is treated in an analogous way to writing an array name without a subscript. The Objective-C compiler automatically produces a pointer to the specified function. An ampersand is permitted in front of the function name, but it’s not required.
