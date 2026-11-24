Figure 13.1 illustrates the link made between intPtr and count. The directed line illustrates the idea that intPtr does not directly contain the value of count, but contains a pointer to the variable count.

![](bbox=[0.35, 0.17, 0.65, 0.22])

# Figure 13.1 Pointer to an integer

To reference the contents of count through the pointer variable intPtr, you use the indirection operator, which is the asterisk (*). If x were defined to be of type int, the statement

```
x = *intPtr;
```

would assign the value that is indirectly referenced through intPtr to the variable x. Because intPtr was previously set pointing to count, this statement would have the effect of assigning the value contained in the variable count—which is 10—to the variable x. Program 13.11 incorporates the previous statements and illustrates the two fundamental pointer operators: the address operator (&) and the indirection operator (*).

# Program 13.11

```
// Program to illustrate pointers

#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int count = 10, x;
    int *intPtr;

    intPtr = &count;
    x = *intPtr;

    NSLog (@"count = %i, x = %i, count, x);

    [pool drain];
    return 0;
}
```

# Program 13.11 Output

```
count = 10, x = 10
```

The variables count and x are declared to be integer variables in the normal fashion. On the next line, the variable intPtr is declared to be of type “pointer to int.” Note that the two lines of declarations could have been combined into a single line:

```
int count = 10, x, *intPtr;
```