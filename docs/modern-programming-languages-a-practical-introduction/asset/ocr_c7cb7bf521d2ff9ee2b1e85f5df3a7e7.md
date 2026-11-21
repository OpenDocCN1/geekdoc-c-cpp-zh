Although FormattedInteger works, it is ugly. It is not written in a fully object-oriented style. It has no comments. Your job is to replace it with a more beautiful implementation of the same thing, using three separate classes for the three different behaviors of FormattedInteger. Your implementation must use a fully object-oriented style (eliminating the enumerations); “factor out” redundant code and variables into superclasses, as necessary; provide polymorphism, using a new FormattedInteger as a common superclass or interface for the three classes; be generally beautiful, neat, and well commented; and still work.

Extensive testing is not necessary, but you might be interested in seeing the code run with a graphical user interface. The class FormattedIntegerDemo, available on this book’s Web site, can be run as an application or as an applet. In its current form it runs using the original FormattedInteger class. You should be able to make it run with your classes by changing only the initializers on these three declarations:

```
private FormattedInteger decimal =
    new FormattedInteger(FormattedInteger.PLAIN);
private FormattedInteger hex =
    new FormattedInteger(FormattedInteger.HEX);
private FormattedInteger octal =
    new FormattedInteger(FormattedInteger.OCTAL);
```

To make this work you must still use the name FormattedInteger, as a superclass or an interface, so that it can still serve as a common type for the three objects.

# Exercise 3

Suppose two reference variables x and y have the declared types R and S like this:

```
R x;
S y;
```

When the types guarantee that this is safe (i.e., when S is a subtype of R), Java will allow the assignment x = y, coercing the value of y to type R. When the types guarantee that this cannot work (i.e., when no object of type S can also have type R), Java will forbid the assignment x = y. When neither of these conditions holds, the assignment might or might not be possible at runtime, and Java will permit it only with an explicit type cast, x = (R) y. (This kind of type cast is called a downcast.) With this explicit type cast, the Java language system performs a runtime check to make sure that the exact class of y at runtime is in the type R.