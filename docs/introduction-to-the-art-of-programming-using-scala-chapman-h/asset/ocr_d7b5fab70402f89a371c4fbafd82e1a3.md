Int, Scala keeps everything as Ints. In the case of division, the decimal answer you might expect is truncated and the fractional part is thrown away. Note that it is not rounded, but truncated. Why is this? It is because in integer arithmetic, the value of 5/2 is not 2.5. It is 21. That is to say that when you divide five by two, you get two groups of two with one remainder. At some point in your elementary education, when you first learned about division, this is how you were actually told to think about it. At that time you only had integers to work with so this is wise make sense.

Scala is just doing what you did when you first learned division. It is giving you the whole number part of the quotient with the fractional part removed. This fractional part is normally expressed as a remainder. There is another operation called modulo that is represented by the percent sign that gives us the remainder after division. Here we can see it in action.

```
scala> 5/2
res3: Int = 1
```

The modulo operator is used quite a bit in computing because it is rather handy for expressing certain ideas. You should take some time to re-familiarize yourself with it. You might be tempted to say that this would be your first time dealing with it, but in reality, this is exactly how you did this division yourself before you learned about decimal notation for fractions.

What if you really wanted 2.5 for the division? Well, 2.5 in Scala is a Double. We can get this by doing division on Doubles.

```
scala> 5.0/2.0
res4: Double = 2.5
```

All of our basic numeric operations work for Doubles as well. Play around with them some and see how they work. You can also build larger expressions. Put in multiple operators, and use some parentheses.

One last thing before we move on to other types is to see what happens when you combine a Double and an Int in an expression. Consider this example:

```
scala> 5.0/2
res5: Double = 2.5
```

Here we have a Double divided by an Int. The result is a Double. When you combine numeric values in expressions, Scala will change one to match the other. The choice of which one to change is fairly simple. It changes the one that is more restrictive to the one that is less restrictive. In this case, anything that is an Int is also a Double, but not all values that are Doubles are Ints. So the logical path is to make the Int into a Double and do the operation that way.

# 3.2 Objects and Methods

One of the features of the Scala language is that all the values in Scala are OBJECTS. The term object in reference to programming means something that combines data and the functionality on that data. In Scala we refer to the things that an object knows how to do as METHODS. The normal syntax for calling a method on an object is to follow the object by a period (which we normally read as “dot”) and the name of the method. Some methods