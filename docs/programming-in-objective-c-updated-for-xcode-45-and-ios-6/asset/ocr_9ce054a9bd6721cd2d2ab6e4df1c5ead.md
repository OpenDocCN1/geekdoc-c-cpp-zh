initializes the first three values of sample_data to 100, 0, 300, 0, and 500.5 and sets the remaining 497 elements to 0.

By enclosing an element number in a pair of brackets, you can initialize specific array elements in any order. For example,

```
int x = 1233;
int a[] = { [9] = x + 1, [2] = 3, [1] = 2, [0] = 1 };
```

defines a 10-element array called a (based on the highest index in the array) and initializes the last element to the value of x + 1 (1234). In addition, it initializes the first three elements to 1, 2, and 3, respectively.

# Character Arrays

Program 13.2 illustrates how you can use a character array. However, one point is worthy of discussion. Can you spot it?

# Program 13.2

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    char word[] = { 'H', 'e', 'l', 'l', 'o', '!', '\0' };
    int i;

    for ( i = 0; i < 6; ++i )
        NSLog (@"%c", word[i]);

    [pool drain];

    return 0;
}
```

# Program 13.2 Output

```
H
e
l
l
o
!
```

The most notable point in the preceding program is the declaration of the character array word. The array makes no mention of the number of elements. The Objective-C language enables you to define an array without specifying the number of elements. In this case, the size of the array is determined automatically based on the number of