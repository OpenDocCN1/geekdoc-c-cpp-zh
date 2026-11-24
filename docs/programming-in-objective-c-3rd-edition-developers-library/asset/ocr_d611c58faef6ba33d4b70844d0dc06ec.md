```
int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];
    Fraction *myFraction;
    // Create an instance of a Fraction
    myFraction = [Fraction alloc];
    myFraction = [myFraction init];
    // Set fraction to 1/3
    [myFraction setNumerator: 1];
    [myFraction setDenominator: 3];
    // Display the fraction using the print method
    NSLog (@"The value of myFraction is: ");
    [myFraction print];
    [myFraction release];
    [pool drain];
    return 0;
}
```

# Program 3.2 Output

The value of myFraction is:
1/3

As you can see from the comments in Program 3.2, the program is logically divided into three sections:

+   - @interface section
+   - @implementation section
+   - program section

The @interface section describes the class, its data components, and its methods, whereas the implementation section contains the actual code that implements these methods. Finally, the program section contains the program code to carry out the intended purpose of the program.

Each of these sections is a part of every Objective-C program, even though you might not need to write each section yourself. As you'll see, each section is typically put in its own file. For now, however, we keep it all together in a single file.

# The @interface Section

When you define a new class, you have to do a few things. First, you have to tell the Objective-C compiler where the class came from. That is, you have to name its parent class. Second, you have to specify what type of data is to be stored in the objects of this