as that of C. Finally, the language should come with a large set of libraries to support applications in all areas of modern computing.

Java's portability, small code footprint, conventional syntax, and support for compile-time type checking gave it an immediate advantage over Smalltalk. Nevertheless, it adopted many of the features of Smalltalk, including runtime garbage collection and the use of references instead of explicit pointers, which make Java a safer language than C or C++. Moreover, unlike C++, Java is not a hybrid of object-oriented and procedural languages, but is purely object oriented, with one exception. In Java, the scalar data types (also called primitive types) are not objects, for reasons of efficiency.

In this section, we give an overview of the features of Java that support object-oriented programming. In the process, you will see that the language not only allows the programmer to write Smalltalk code in C-like syntax but also represents some advances on the Smalltalk way of developing programs.

# ## 5.3.1 Basic Elements of Java: Classes, Objects, and Methods

As in Smalltalk, a Java application instantiates the appropriate classes and gets the resulting objects to do things by calling methods on them (note the change in terminology, compared to Smalltalk's "sending messages to them"). The only exceptions to this are the use of the scalar types, such as int, float, and char, which appear as operands in expressions or are passed as arguments to methods or returned as their values. Classes such as String are already available in the standard java.lang package, or may be imported from other packages, such as java.util or javax.swing. Programmer-defined classes can also be placed in their own packages for import in any applications.

The syntax of variable declaration, object instantiation, and method calls in Java closely resembles that of variable declarations and function calls in C. Variable declaration and object instantiation use the following syntax:

```
`<class name> <variable name> = new <class name>(<argument-1>, . . . , argument-n>);`
```

and a method call, as in Smalltalk, places the object to the left of the method name:

```
`<object>.<method name>(<argument-1>, . . . , argument-n>)`
```

For example, let's assume that someone has defined a new class called Complex for complex numbers and placed it in a package called numbers. The following short application creates two complex numbers, adds them, and displays the results in the terminal window:

```
```java
import numbers.Complex;

public class TestComplex{
    static public void main(String[] args){
        Complex c1 = new Complex(3.5, 4.6);
        Complex c2 = new Complex(2.0, 2.0);
        Complex sum = c1.add(c2);
        System.out.println(sum);
    }
}
```
```