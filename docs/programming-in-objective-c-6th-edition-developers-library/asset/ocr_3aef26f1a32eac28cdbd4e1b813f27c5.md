If w1 is a short int that is 16 bits long and is set equal to hexadecimal a52f, taking the ones complement of this value produces a result of hexadecimal 5ad0:

Click here to view code image

| w1 | 1010 | 0101 | 0010 | 1111 | 0xa52f |
|---|---|---|---|---|---|
| ~w1 | 0101 | 1010 | 1101 | 0000 | 0x5ad0 |

The ones complement operator proves useful when you don't know the precise bit size of the quantity that you are dealing with in an operation, and its use can help make a program less dependent on the particular size of an integer data type. For example, to set the low-order bit of an int called w1 to 0, you can AND w1 with an int consisting of all 1s except for a single 0 in the rightmost bit. So, a statement in C such as this one works fine on machines on which an integer is represented by 32 bits:

```
w1 &= 0xFFFFFFFE;
```

If you replace the preceding statement with this one, w1 will be ANDed with the correct value on any machine:

```
w1 &= ~1;
```

This is because the ones complement of 1 will be calculated and will consist of as many leftmost 1 bits as necessary to fill the size of an int (63 leftmost bits on a 64-bit integer system).

Now it is time to show an actual program example that illustrates the use of the various bit operators (see Program 10.4).

# Program 10.4

Click here to view code image

```
// Bitwise operators illustrated
#import <Foundation/Foundation.h>
int main (int argc, char * argv[])
{
    @autoreleasepool {
        unsigned int w1 = 0xA0A0A0A0, w2 = 0xFFFF0000,
                     w3 = 0x00007777;

        NSLog (@"%x %x %x", w1 & w2, w1 | w2, w1 ^ w2);
        NSLog (@"%x %x %x", ~w1, ~w2, ~w3);
        NSLog (@"%x %x %x %x", w1 ^ w1, w1 & ~w1, w1 | w2 | w3);
        NSLog (@"%x %x", w1 | w2 & w3, w1 | w2 & ~w3);
        NSLog (@"%x %x", ~(w1 & ~w2), ~(w1 | ~w2));
    }

    return 0;
}
```

# Program 10.4 Output

```
a0a00000 ffffa0a0 5f5fa0a0
```