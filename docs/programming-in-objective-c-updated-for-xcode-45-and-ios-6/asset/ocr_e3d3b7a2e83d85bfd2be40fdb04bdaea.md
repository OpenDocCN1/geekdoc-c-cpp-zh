As with one-dimensional arrays, the entire array need not be initialized. A statement such as the following initializes only the first three elements of each row of the matrix to the indicated values:

```
int M[4][5] = {
    { 10, 5, -3 },
    { 9, 0, 0 },
    { 32, 20, 1 },
    { 0, 0, 8 }
};
```

The remaining values are set to 0. Note that, in this case, the inner pairs of braces are required to force the correct initialization. Without them, the first two rows and the first two elements of the third row would have been initialized instead. (Verify for yourself that this would be the case.)

# Functions

The NSLog routine is an example of a function that you have used in every program so far. Indeed, every program also has used a function called main. Let's go back to the first program you wrote (Program 2.1), which displayed the phrase “Programming is fun.” at the terminal.

```
#import <Foundation/Foundation.h>

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    NSLog (@"Programming is fun.");
    [pool drain];

    return 0;
}
```

This function, called printMessage, produces the same output:

```
void printMessage (void)
{
    NSLog (@"Programming is fun.");
}
```

The only difference between printMessage and the function main from Program 2.1 is the first line: The first line of a function definition tells the compiler four things about the function:

+   - Who can call it
+   - The type of value it returns
+   - Its name
+   - The number and type of arguments it takes