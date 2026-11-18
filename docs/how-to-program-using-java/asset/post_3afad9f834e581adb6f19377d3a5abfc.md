
The distinction between these two is straightforward. Anything defined to be public is available to any program that might make use of the class, while anything defined as private is available only to the class itself.

This is a very powerful mechanism. It means that, as long as the public part of the class (the interface) remains constant, the private part can be changed if needed. This means that a programmer using the class needs only know about the class's public face; the private face remains hidden and can be changed. At the same time, the programmer working on the class can change the details of the private part, perhaps to implement something more efficiently, without risking any unpleasant effects to programs that use the class.

An analogy would be the controls of a car. The normal controls – the steering wheel, pedals, handbrake, and so on – remain constant and form the public interface to the car's engine. Any changes that, say, a mechanic might make to the engine itself are totally independent of this interface; anything that changes in the engine is private and is something that the driver doesn't need to know anything about. The public interface of the car always works in the same way, and this should not be altered by any changes made to the engine.

The convention used in this chapter (and throughout this book) will be that attributes are always defined with private scope, and methods usually with public scope. This is not required, but it is easily the most common approach. It also allows for a powerful and secure mechanism called data hiding, as we will see later in Chapter 13.

Finally, let's define some attributes and methods!

## Attribute and method definitions

We have taken a theoretical look at attributes and methods, and discussed why they are usually split between having private and public scope respectively. Now it would make sense to define some attributes and methods and see them in practice.

We shall return to an earlier example, which we first saw in Chapter 6 – a class to represent a duck. Recall that, for Mr Martimerne's purposes, a duck has a name, age, and value. These would be stored as attributes – a name as a String, age as an int, and value as a double. Since all the attributes we expect to encounter in this book are private, their declarations would be:

```
private String name;
private int age;
private double value;
```

Let us extend the duck class somewhat; since each duck is permitted to waddle freely about the reserve, we can provide attributes to store the duck's location, should Mr Martimerne ever need to track them. Assuming all the ducks are on the ground, we can achieve this with two attributes, storing the duck's x and y position as int values (double would also be acceptable, but it's unlikely we'll even need to get down to that degree of accuracy):

```
private int x, y;
```

1 If we allowed the ducks to go upwards we would soon be embroiled in the three-dimensional version of Pythagoras's theorem. That alone is reason enough to simplify the problem.

Since attributes tend to be found at the top of a source file, so far our class will look something like this:

```
// History block
public class Duck
{
    private String name;
    private int age, x, y;
    private double value;

    // Methods
}
```

Next we move onto the methods. It is usually a good idea to have methods which allow access to at least some of the private attributes (known as accessor or selector methods). We will look at this in more detail in Chapter 13, but for the moment we'll just add a few likely methods.

The methods that a class would have depends, of course, on the needs of the programs that would use the class. In the current example, the Duck class will be extended with a few possibilities:

- a method to do nothing more than return the duck's age (an accessor method);
- a method to display the duck's name and position neatly;
- a method to determine how far away the duck is from a particular position (this position would be provided as two parameters, one for the x coordinate and one for the y coordinate);

Each method can be defined from its description, provided we know the type of value it will return, and the types of any parameters it takes. For example, we know the duck's age is stored as an int value, and such a method will take no parameters, so the declaration of a method to access this attribute will be just:

```
public int getAge ()
```

The other methods would be declared as follows:

```
public void printNeatly ()
```

This method, called printNeatly, does not require any parameters and does not return a value.2

```
public double distanceFrom (int someX, int someY)
```

This method requires x and y coordinates as parameters, and returns a double value.3

2 There is a common convention among Java programmers that each class should have a method called toString () that provides much the same information as the printNeatly () method here. Defining such a method allows us to pass an instance of the class to the System.out.print () and println () methods. In fact, a default version of the toString () method is defined for all classes. Why not write a simple program to see what this default version does?

3 There may be a loss of precision if the calculation returned an int value – how far is (1,1) from (0,0), for example?

So far we have the definitions of the methods; the implementations themselves will need to be added later. For the moment the class looks like this:

```
public class Duck
{
  // Attributes
  private String name;
  private int age, x, y;
  private double value;

  // Methods
  public int getAge ()
  {
    // implementation here
  }

  public void printNeatly ()
  {
    // implementation here
  }

  public double distanceFrom (int someX, int someY)
  {
    // implementation here
  }

}
```

Remember that while the Java is correct in this example this is not a complete definition of the class. The implementations of the methods are still missing but, before adding these, there is one more method to include.

## The constructor

There is one last method to add. We have seen that to declare an object the programmer specifies the type of the object to be declared, provides an identifier, and calls the constructor.

```
<class name> <identifier> = new <constructor>();
```

The constructor is the special method that takes care of creating an instance of the class, an object. The name of the class and the constructor are, obviously, the same. If the constructor has been defined to take parameters these are also provided in the brackets. The name of the constructor should be written in exactly the same as the name of the class given at the top of the file; this includes the case of the letters. Any mistake will mean that the method is not recognised as the constructor.

Happily what the constructor needs to do is taken care of automatically. All of the memory happens behind the scenes and the programmer does not need to worry about it. The constructor may also assign default values for some of the attributes; comments should be added to the header file to document this (and explain the values that are used) if this is the case. It is very poor if the implementation of the constructor (or any other method for that matter) has to be examined to determine exactly what it does.

In this case the constructor does not take any parameters. The declaration is just:

```java
public Duck () // Constructor
```

The addition of a constructor gives an almost complete definition file for the Duck class, but now some implementations are needed.

## The implementations

The final part of defining a class is to add Java statements that implement the methods. Any Java statements can be used, even ones that we haven't met yet! Let's take each of the example methods in turn.

```java
public int getAge ()
```

This method does nothing more complicated than finding the value of an attribute and passing it back (or "returning") it to whatever called the method. The statement to do this in Java is simply return.

```java
public int getAge ()
{
    return age;
}
```

The next method:

```java
public void printNeatly ()
```

needs to do some output. The exact format of this output would probably be determined by the application, but some sequence of System.out.print lines will be needed, such as:

```java
public void printNeatly ()
{
    System.out.println ("Name: " + name);
    System.out.println ("Position: " + x + ", " + y);
}
```

This method does not return a value. The statements are simply executed in the order shown.

The next method requires a calculation:

```java
public double distanceFrom (int someX, int someY)
```

A small amount of geometry is needed, in fact Pythagoras' theorem. Without boring you with the mathematical details, the required calculation is:

```java
public double distanceFrom (int someX, int someY)
{
    return Math.sqrt ((double) (((someX - x) * (someX - x))
            + ((someY - y) * (someY - y))));
}
```

4 Actually, a constructor can take parameters. An obvious possibility is some initial values for the attributes of the class. If this is required the prototype has the types of the parameters specified in the brackets as you might expect.
