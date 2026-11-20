constructor, or block. As instance variables are announced in a class, these variables are built when an object of the class is created and removed when the object is omitted. Also, you can apply access specifiers with these variables.

To illustrate with an example:

```
// C# program to illustrate the
// Instance variables
using System;
class Marks {
    // These variables are instance
    // variables.
    // These variables are in a class and
    // are not inside any function
    int engMarks;
    int mathsMarks;
    int phyMarks;
    // Main Method
    public static void Main(String[]
args)
    {
        // first object
        Marks obj1 = new Marks();
        obj1.engMarks = 90;
        obj1.mathsMarks = 80;
        obj1.phyMarks = 93;
        // second object
        Marks obj2 = new Marks();
        obj2.engMarks = 95;
        obj2.mathsMarks = 70;
        obj2.phyMarks = 90;
    }
}
```