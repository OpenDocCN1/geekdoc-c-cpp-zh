
```
NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

Fraction *f1 = [[Fraction alloc] init];
Fraction *f2 = [[Fraction alloc] init];
Fraction *result = [[Fraction alloc] init];
Complex *c1 = [[Complex alloc] init];
Complex *c2 = [[Complex alloc] init];
Complex *compResult;

[f1 setTo: 10 over: 10];
[f2 setTo: 2 over: 15];

[c1 setReal: 10.0 andImaginary: 2.5];
[c2 setReal: -5.0 andImaginary: 3.2];

// add and print 2 complex numbers

[c1 print]; NSLog (@"   +"); [c2 print];
NSLog (@"   =");
compResult = [c1 add: c2];
[compResult print];

NSLog (@"\n");

[c1 release];
[c2 release];
[compResult release];

// add and print 2 fractions

[f1 print]; NSLog (@"   +"); [f2 print];
NSLog (@"   =");
result = [f1 add: f2];
[result print];

[f1 release];
[f2 release];
[result release];

// pool drain

[pool drain];

return 0;
}
```

## 190 Chapter 9 Polymorphism, Dynamic Typing, and Dynamic Binding

## Program 9.1 Output

```
18 + 2.5i
- 5 + - 3.2i
----------------
13 + 5.71i
1/10
+
2/15
----------------
7/30
```

Note that both the Fraction and Complex classes contain add: and print methods. So when executing the message expressions

```
compResult = [c1 add: c2];
[compResult print];
```

how does the system know which methods to execute? It's simple: The Objective-C runtime knows that c1, the receiver of the first message, is a Complex object. Therefore, it selects the add: method defined for the Complex class.

The Objective-C runtime system also determines that compResult is a Complex object, so it selects the print method defined in the Complex class to display the result of the addition. The same discussion applies to the following message expressions:

```
fracResult = [f1 add: f2];
[fracResult print];
```

> **Note**
> 
> As described more completely in Chapter 13, "Underlying Language Features," the system always carries information about the class to which an object belongs. This enables it to make these key decisions at runtime instead of at compile time.

The corresponding methods from the Fraction class are chosen to evaluate the message expression based on the class of f1 and fracResult.

As mentioned, the capability to share the same method name across different classes is known as polymorphism. Polymorphism enables you to develop a set of classes that each can respond to the same method name. Each class definition encapsulates the code needed to respond to that particular method, and this makes it independent of the other class definitions. This also enables you to later add new classes that can respond to methods with the same name.

**Note**
Before leaving this section, note that both the Fraction and Complex classes should be responsible for releasing the results that are produced by their add: methods, and not the test program. In fact, these objects should be autoreleased. We’ll talk about that more in Chapter 18, “Copying Objects.”

## Dynamic Binding and the id Type

Chapter 4 briefly touched on the id data type and noted that it is a generic object type. That is, id can be used for storing objects that belong to any class. The real power of this data type is exploited when it’s used this way to store different types of objects in a variable during the execution of a program. Study Program 9.2 and its associated output.

## Program 9.2

```
// Illustrate Dynamic Typing and Binding

#import "Fraction.h"
#import "Complex.h"

int main (int argc, char *argv[])
{
    NSAutoreleasePool * pool = [[NSAutoreleasePool alloc] init];

    id      dataValue;
    Fraction *f1 = [[Fraction alloc] init];
    Complex *c1 = [[Complex alloc] init];

    [f1 setTo: 2 over: 5];
    [c1 setReal: 10.0 andImaginary: 2.5];

    // first dataValue gets a fraction
    dataValue = f1;
    [dataValue print];

    // now dataValue gets a complex number
    dataValue = c1;
    [dataValue print];

    [c1 release];
    [f1 release];

    [pool drain];

    return 0;
}
```

## Chapter 9 Polymorphism, Dynamic Typing, and Dynamic Binding

## Program 9.2 Output

```
2/5
10 + 2.5i
```

The variable dataValue is declared as an id object type. Therefore, dataValue can be used to hold any type of object in the program. Note that no asterisk is used in the declaration line:

```
id dataValue;
```

The Fraction f1 is set to 2/5, and the Complex number c1 is set to (10 + 2.5i). The assignment

```
dataValue = f1;
```

stores the Fraction f1 in dataValue. Now, what can you do with dataValue? Well, you can invoke any of the methods that you can use on a Fraction object with dataValue, even though the type of dataValue is an id and not a Fraction. But if dataValue can store any type of object, how does the system know which method to invoke? That is, when it encounters the message expression

```
[dataValue print];
```

how does it know which print method to invoke? You have print methods defined for both the Fraction and Complex classes.

As noted previously, the answer lies in the fact that the Objective-C system always keeps track of the class to which an object belongs. It also lies in the concepts of dynamic typing and dynamic binding—that is, the system makes the decision about the class of the object, and, therefore, which method to invoke dynamically, at runtime instead of at compile time.

So during execution of the program, before the system sends the print message to dataValue, it first checks the class of the object stored inside dataValue. In the first case of Program 9.2, this variable contains a Fraction, so the print method defined in the Fraction class is used. This is verified by the output from the program.

In the second case, the same thing happens. First, the Complex number c1 is assigned to dataValue. Next, the following message expression is executed:

```
[dataValue print];
```

This time, because dataValue contains an object belonging to the Complex class, the corresponding print method from that class is selected for execution.

This is a simple example, but you can extrapolate this concept to more sophisticated applications. When combined with polymorphism, dynamic binding and dynamic typing enable you to easily write code that can send the same message to objects from different classes.

For example, consider a draw method that can be used to paint graphical objects on the screen. You might have different draw methods defined for each of your graphical objects, such as text, circles, rectangles, windows, and so on. If the particular object to be draw is stored inside an id variable called currentObject, for example, you could paint it on the screen simply by sending it the draw message:

```
[currentObject draw];
```

You could even test it first to ensure that the object stored in currentObject actually responds to a draw method. You’ll see how to do that later in this chapter, in the section called “Asking Questions About Classes.”

## Compile Time Versus Runtime Checking

Because the type of object stored inside an id variable can be indeterminate at compile time, some tests are deferred until runtime—that is, while the program is executing.

Consider the following sequence of code:

```
Fraction *f1 = [[Fraction alloc] init];
[f1 setReal: 10.0 andImaginary: 2.5];
```

Recalling that the setReal:andImaginary: method applies to Complex numbers and not fractions, the following message is issued when you compile the program containing these lines:

```
prog3.m: In function ‘main’:
prog3.m:13: warning: ‘Fraction’ does not respond to ‘setReal:andImaginary:’
```

The Objective-C compiler knows that f1 is a Fraction object because it has been declared that way. It also knows that when it sees the message expression

```
[f1 setReal: 10.0 andImaginary: 2.5];
```

the Fraction class does not have a setReal:andImaginary: method (and did not inherit one, either). Therefore, it issues the warning message shown previously.

Now consider the following code sequence:

```
id dataValue = [[Fraction alloc] init];
...
[dataValue setReal: 10.0 andImaginary: 2.5];
```

These lines do not produce a warning message from the compiler because the compiler doesn’t know what type of object is stored inside dataValue when processing your source file.

No error message is reported until you run the program containing these lines. The error looks something like this:

```
obj: Fraction: does not recognize selector -setReal:andImaginary:
dynamics: received signal: Abort trap
When attempting to execute the expression
[dataValue setReal: 10.0 andImaginary: 2.5];
```

The runtime system first checks the type of object stored inside dataValue. Because dataValue has a Fraction stored in it, the runtime system checks to ensure that the
