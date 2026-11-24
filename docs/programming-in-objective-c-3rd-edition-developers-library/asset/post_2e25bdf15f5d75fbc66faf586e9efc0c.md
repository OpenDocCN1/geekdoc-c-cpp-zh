
id dataValue;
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

## Program 9.2 Output

2/5
10 + 2.5i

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

So during execution of the program, before the system sends the print message to dataValue, it first checks the class of the object stored inside dataValue. In the first case of Program 9.2, this variable contains a Fraction object, so the print method defined in the Fraction class is used. This is verified by the output from the program.

In the second case, the same thing happens. First, the Complex number c1 is assigned to dataValue. Next, the following message expression is executed:

```
[dataValue print];
```

This time, because dataValue contains an object belonging to the Complex class, the corresponding print method from that class is selected for execution.

This is a simple example, but you can extrapolate this concept to more sophisticated applications. When combined with polymorphism, dynamic binding and dynamic typing enable you to easily write code that can send the same message to objects from different classes.

For example, you consider a draw method that can be used to paint graphical objects on the screen. You might have different draw methods defined for each of your graphical objects, such as text, circles, rectangles, windows, and so on. If the particular object to be drawn is stored inside an id variable called currentObject, for example, you could paint it on the screen simply by sending it the draw message:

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

Recalling that the setReal:andImaginary: method applies to complex numbers and not fractions, the following message is issued when you compile the program containing this line:

> "Fraction' may not respond to 'setReal:andImaginary:'"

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

These lines do not produce a warning message from the compiler because the compiler doesn't know what type of object is stored inside dataValue when processing your source file (No, the compiler doesn't see that earlier a Fraction object was stored inside that variable!).

No error message is reported until you run the program containing these lines. The program crashes, and the error contains a bunch of lines, one of which looks like this:

```
-[Fraction setReal:andImaginary:]: unrecognized selector sent to instance 0x103f00
```

When the program is executing, the system first checks the type of object stored inside dataValue. Because dataValue has a Fraction stored in it, the runtime system looks for a method setReal:andImaginary: defined in the Fraction class. Because it can't find such a method, the error message shown previously is issued and the program is terminated.

## The id Data Type and Static Typing

If an id data type can be used to store any object, why don't you just declare all your objects as type id? For several reasons, you don't want to get into the habit of overusing this generic class data type.

First, when you define a variable to be an object from a particular class, you're using what's known as static typing. The word static refers to the fact that the type of object that will be stored in the variable is being explicitly declared. So the class of the object stored in that type is predetermined, or static. When you use static typing, the compiler ensures, to the best of its ability, that the variable is used consistently throughout the program. The compiler can check to ensure that a method applied to an object is defined or inherited by that class; if not, it issues a warning message. Thus, when you declare a Rectangle variable called myRect in your program, the compiler checks that any methods you invoke on myRect are defined in the Rectangle class or are inherited from its superclass.

> **Note**
> Certain techniques make it possible to invoke methods that are specified by a variable, in which case the compiler can't check that for you.

However, if this check is performed for you at runtime anyway, why do you care about static typing? You care because it's better to get your errors during the compilation phase of your program than during the execution phase. If you leave it until runtime, you might not even be the one running the program when the error occurs. If your program is put into production, some poor unsuspecting user might discover when running the program that a particular object does not recognize a method by having the program crash on her.

Another reason for using static typing is that it makes your programs more readable.

Consider the following declaration:

```
id f1;
versus
Fraction *f1;
```

Which do you think is more understandable—that is, which makes the intended use of the variable f1 clearer? The combination of static typing and meaningful variable names (which we intentionally did not choose in the previous example) can go a long way toward making our program more self-documenting.

## Argument and Return Types with Dynamic Typing

If you use dynamic typing to invoke a method, note the following rule: If a method with the same name is implemented in more than one of your classes, each method must agree on the type of each argument and the type of value it returns so that the compiler can generate the correct code for your message expressions.

The compiler performs a consistency check among each class declaration it has seen. If one or more methods conflict in either argument or return type, the compiler issues a warning message. For example, both the Fraction and Complex classes contain add: methods. However, the Fraction class takes as its argument and returns a Fraction object, whereas the Complex class takes and returns a Complex object. If frac1 and myFract are Fraction objects, and compl and myComplex are Complex objects, statements such as

```
result = [myFract add: frac1];
```

and

```
result = [myComplex add: compl];
```

do not cause any problems. This is because, in both cases, the receiver of the message is statically typed and the compiler can check for consistent use of the method as it is defined in the receiver's class.

If dataValue1 and dataValue2 are id variables, the statement

```
result = [dataValue1 add: dataValue2];
```

causes the compiler to generate code to pass the argument to an add: method and handle its returned value by making assumptions.

At runtime, the Objective-C runtime system will check the actual class of the object stored inside dataValue1 and select the appropriate method from the correct class to execute. However, in a more general case, the compiler might generate the incorrect code to pass arguments to a method or handle its return value. This would happen if one method took an object as its argument and the other took a floating-point value, for example. Or
