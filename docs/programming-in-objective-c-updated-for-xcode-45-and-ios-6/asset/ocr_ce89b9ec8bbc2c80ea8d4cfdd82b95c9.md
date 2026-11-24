sequences through the first 100 elements of the array grades (elements 0–99) and adds the value of each grade into sum. When the for loop is finished, the variable sum contains the total of the first 100 values of the grades array (assuming that sum was set to before the loop was entered).

As with other types of variables, you must declare arrays before you can use them. Declaring an array involves declaring the type of element that will be contained in the array, such as int, float, or an object, as well as the maximum number of elements that will be stored inside the array.

# The definition

```
Fraction *fractions [100];
```

defines fractions to be an array containing 100 fractions. You can make valid references to this array by using subscripts 0–99.

# The expression

```
fractions[2] = [fractions[0] add: fractions[1]];
```

invokes the Fraction’s add: method to add the first two fractions from the fractions array and stores the result in the third location of the array.

Program 13.1 generates a table of the first 15 Fibonacci numbers. Try to predict its output. What relationship exists between each number in the table?

# Program 13.1

```
// Program to generate the first 15 Fibonacci numbers
#import <Foundation/Foundation.h>

int main (int argc, char * argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    int Fibonacci [15], i;

    Fibonacci[0] = 0; /* by definition */
    Fibonacci[1] = 1; /* ditto */

    for ( i = 2; i < 15; ++i )
        Fibonacci[i] = Fibonacci[i-2] + Fibonacci[i-1];

    for ( i = 0; i < 15; ++i )
        NSLog (@"%i", Fibonacci[i]);

    [pool drain];

    return 0;
}
```