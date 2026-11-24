This line says that myFract is an object of type Fraction; that is,
myFract is used to store values from your new Fraction class. The
asterisk (*) in front of myFraction says that myFract is actually a pointer
to a Fraction. In fact, it points to the structure that contains the data for a
particular instance from the Fraction class.

Now that you have an object to store a Fraction, you need to create one, just
like you ask the factory to build you a new car. This is done with the following
line:

```
myFract = [Fraction new];
```

You want to allocate memory storage space for a new fraction. The expression

```
[Fraction new]
```

sends a message to your newly created Fraction class. You are asking the
Fraction class to apply the new method, but you never defined a new
method, so where did it come from? The method was inherited from a parent
class.

You are now ready to set the value of your Fraction. The program lines

```
[myFract setNumerator: 1];
[myFract setDenominator: 3];
```

do just that. The first message statement sends the setNumerator: message
to myFract. The argument that is supplied is the value 1. Control is then sent
to the setNumerator: method you defined for your Fraction class. The
Objective-C runtime system knows that it is the method from this class to use
because it knows that myFract is an object from the Fraction class.

Inside the setNumerator: method, the single program line in that method
takes the value passed in as the argument and stores it in the instance variable
numerator. So, you have effectively set the numerator of myFract to 1.

The message that invokes the setDenominator: method on myFract
follows next, and works in a similar way.

With the fraction being set, Program 18.2 then calls the two getter methods
numerator and denominator to retrieve the values of the corresponding
instance variables from myFract. The results are then passed to printf ()
to be displayed.

The program next invokes the print method. This method displays the value of
the fraction that is the receiver of the message. Even though you saw in the
program how the numerator and denominator could be retrieved using the getter
methods, a separate print method was also added to the definition of the
Fraction class for illustrative purposes.

The last message in the program