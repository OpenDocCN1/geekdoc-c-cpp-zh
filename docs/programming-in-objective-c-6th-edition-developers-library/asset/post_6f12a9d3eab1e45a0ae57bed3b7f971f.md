
method or function and is *not* preceded by the keyword `extern`, like this:

```
int gMoveNumber;
```

Here, an initial value can be optionally assigned to the variable, as shown previously.

The second way to define an external variable is to declare the variable outside any function, placing the keyword `extern` in front of the declaration and explicitly assigning an initial value to it, like this:

```
extern int gMoveNumber = 0;
```

However, this is not the preferred way to do this, and the compiler warns you that you've declared the variable `extern` and assigned it a value at the same time. That's because using the word `extern` makes it a declaration for the variable, not a definition. Remember, a declaration doesn't cause storage for a variable to be allocated, but a definition does. The previous example violates this rule by forcing a declaration to be treated as a definition (by assigning it an initial value).

When dealing with external variables, you can declare a variable as `extern` in many places, but you can define it only once.

Consider a small program example to illustrate the use of external variables. Suppose we have defined a class called `Foo`, and we type the following code into a file called `main.m`:

Click here to view code image

```
#import "Foo.h"
int gGlobalVar = 5;
int main (int argc, char *argv[])
{
    @autoreleasepool {
        Foo *myFoo = [[Foo alloc] init];
        NSLog (@"%i", gGlobalVar);
        [myFoo setgGlobalVar: 100];
        NSLog (@"%i", gGlobalVar);
    }
    return 0;
}
```

The definition of the global variable `gGlobalVar` in the previous program makes its value accessible by any method (or function) that uses an appropriate `extern` declaration. Suppose your `Foo` method `setgGlobalVar:` looks like this:

Click here to view code image

```
- (void) setgGlobalVar: (int) val
{
    extern int gGlobalVar;
    gGlobalVar = val;
}
```

This program produces the following output:

```
5
100
```

This verifies that the method `setGlobalVar:` can access and change the value of the external variable `gGlobalVar`.

If many methods needed to access the value of `gGlobalVar`, making the `extern` declaration just once at the front of the file would be easier. However, if only one method or a small number of methods needed to access this variable, there is something to be said for making separate `extern` declarations in each such method; it makes the program more organized and isolates the use of the particular variable to those functions that actually use it. Note that if the variable is defined inside the file containing the code that accesses the variable, the individual `extern` declarations are not required.

## Static Variables

The example just shown goes against the notion of data encapsulation and good object-oriented programming techniques. However, you might need to work with variables whose values are shared across different method invocations. Even though it might not make sense to make `gGlobalVar` an instance variable in the `Foo` class, a better approach might be to “hide” it within the `Foo` class by restricting its access to setter and getter methods defined for that class.

You now know that any variable defined outside a method is not only a global variable, but an external one as well. Many situations arise in which you want to define a variable to be global but not external. In other words, you want to define a global variable to be local to a particular module (file). It would make sense to want to define a variable this way if no methods other than those contained inside a particular class definition needed access to the particular variable. You can accomplish this by defining the variable to be `static` inside the file that contains the implementation for the particular class.

If made outside any method (or function), the following statement makes the value of `gGlobalVar` accessible from any subsequent point in the file in which the definition appears, but not from methods or functions contained in other files:

```
static int gGlobalVar = 0;
```

Recall that class methods do not have access to instance variables. (You might want to think about why that’s the case again.) However, you might want a class method to be capable of setting and accessing variables. A simple example is a class allocator method that you want to keep track of the number of objects it has allocated. You would accomplish this task by setting up a static variable inside the implementation file for the class. The allocation method could then access this variable directly because it would not be an instance variable. The users of the class would not need to know about this variable. Because it’s defined as a static variable in the implementation file, its scope is restricted to that file. Users therefore do not have direct access to it, and the concept of data encapsulation is not violated. You could write a method to retrieve the value of this variable if access is needed from outside the class.

Program 10.2 extends the `Fraction` class definition with the addition of two new methods. The `allocF` class method allocates a new `Fraction` and keeps track of how many `Fractions` it has allocated, whereas the `count` method returns that count. Note that this latter method is also a class method. It could have been implemented as an instance method as well, but it makes more sense to ask the class how many instances it has allocated instead of sending the message to a particular instance of the class.

These are the declarations for the two new class methods to be added to the Fraction.h header file:

```
+(Fraction *) allocF;
+(int) count;
```

Notice that the inherited alloc method wasn't overridden here; instead, you defined your own allocator method. Your method will take advantage of the inherited alloc method. Place this code in your Fraction.m implementation file:

Click here to view code image

```
static int gCounter;
@implementation Fraction
+(Fraction *) allocF
{
    extern int gCounter;
    ++gCounter;
    return [Fraction alloc];
}
+(int) count
{
    extern int gCounter;
    return gCounter;
}
// other methods from Fraction class go here
...
@end
```

## Note

> It's not considered good programming practice to override alloc, because this method deals with the physical allocation of the memory. You shouldn't have to get involved at that level.

The static declaration of gCounter makes it accessible to any method defined in the implementation section, yet it does not make it accessible from outside the file. The allocF method simply increments the gCounter variable and then uses the alloc method to create a new Fraction, returning the result. The count method simply returns the value of the counter, thus isolating its direct access from the user.

Recall that the extern declarations are not required in the two methods because the gCounter variable is defined within the file. It simply helps the reader of the method understand that a variable defined outside the method is being accessed. The g prefix for the variable name also serves the same purpose for the reader; for that reason, most programmers typically do not include the extern declarations.

Program 10.2 tests the new methods.

## Program 10.2

```
#import "Fraction.h"
int main (int argc, char * argv[])
{
    @autoreleasepool {
        Fraction *a, *b, *c;
        NSLog (@"Fractions allocated: %i", [Fraction count]);
        a = [[Fraction allocF] init];
        b = [[Fraction allocF] init];
        c = [[Fraction allocF] init];
        NSLog (@"Fractions allocated: %i", [Fraction count]);
    }
    return 0;
}
```

## Program 10.2 Output

```
Fractions allocated: 0
Fractions allocated: 3
```

When the program begins execution, the value of gCounter is automatically set to 0. (Recall that you can override the inherited class initialize method if you want to perform any special initialization of the class as a whole, such as set the value of other static variables to some nonzero values.) After allocating (and then initializing) three Fractions using the allocF method, the count method retrieves the counter variable, which is correctly set to 3. You could also add a setter method to the class if you want to reset the counter or set it to a particular value. You don't need that for this application, though.

## Enumerated Data Types

The Objective-C language enables you to specify a range of values that can be assigned to a variable. An enumerated data type definition is initiated by the keyword enum. Immediately following this keyword is the name of the enumerated data type, followed by a list of identifiers (enclosed in a set of curly braces) that define the permissible values that can be assigned to the type. For example, the following statement defines a data type flag:

```
enum flag { false, true };
```

In theory, this data type can be assigned the values true and false inside the program, and no other values. Unfortunately, the Objective-C compiler does not generate warning messages if this rule is violated. To declare a variable to be of type enum flag, you again use the keyword enum, followed by the enumerated type name, followed by the variable list. So, the following statement defines the two variables endOfData and matchFound to be of type flag:
