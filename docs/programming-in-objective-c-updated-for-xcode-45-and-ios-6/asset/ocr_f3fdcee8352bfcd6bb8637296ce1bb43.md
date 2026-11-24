them to be of type int in the traditional fashion would not have made the intended use of these variables clear.

The following typedef defines a type named NumberObject to be a Number object:

```
typedef Number *NumberObject;
```

Variables subsequently declared to be of type NumberObject, as in NumberObject myValue1, myValue2, myResult;

```
NumberObject myValue1, myValue2, myResult;
```

are treated as if they were declared in the normal way in your program:

```
Number *myValue1, *myValue2, *myResult;
```

To define a new type name with typedef, follow this procedure:

+   1. Write the statement as if a variable of the desired type were being declared.

+   2. Where the name of the declared variable would normally appear, substitute the new type name.

+   3. In front of everything, place the keyword typedef.

As an example of this procedure, to define a type called direction to be an enumerated data type that consists of the directions east, west, north, and south, write out the enumerated type definition and substitute the name Direction where the variable name would normally appear. Before everything, place the keyword typedef:

```
typedef enum { east, west, south, north } Direction;
```

With this typedef in place, you can subsequently declare variables to be of type Direction, as in the following:

```
Direction step1, step2;
```

The Foundation framework has the following typedef definition for NSComparisonResult in one of its header files:

```
typedef enum _NSComparisonResult {
    NSOrderedAscending = -1, NSOrderedSame, NSOrderedDescending
} NSComparisonResult;
```

Some of the methods in the Foundation framework that perform comparisons return a value of this type. For example, Foundation’s string-comparison method, called compare:, returns a value of type NSComparisonResult after comparing two strings that are NSString objects. The method is declared like this:

```
-(NSComparisonResult) compare: (NSString *) string;
```

To test whether two NSString objects called userName and savedName are equal, you might include a line like this in your program:

```
if ( [userName compare: savedName] == NSOrderedSame ) {
    // The names match
}
```