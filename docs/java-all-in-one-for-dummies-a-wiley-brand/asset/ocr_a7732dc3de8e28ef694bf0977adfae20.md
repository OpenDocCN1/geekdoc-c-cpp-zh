![](bbox=[0.09, 0.12, 0.18, 0.19])

# # The Abstract Factory pattern

One common use for abstract classes is to provide a way to obtain an instance of one of several subclasses when you don't know which subclass you need in advance. To do this, you can create an Abstract Factory class that has one or more methods that return subclasses of the abstract class.

Suppose that you want to create a Ball object, but you want to let the user choose whether to use a SoftBall or a BaseBall. To use the Abstract Factory pattern, you create a class (I call it BallFactory) that has a method named getBallInstance(). This method accepts a String parameter that's set to "Base Ball" if you want a BaseBall object or "SoftBall" if you want a SoftBall object.

Here's the factory class:

```
class BallFactoryInstance
{

```

```
public static Ball getBall(String t)
{
    if (s.equalsIgnoreCase("BaseBall"))
        return new BaseBall();
    if (s.equalsIgnoreCase("SoftBall"))
        return new SoftBall();
    return null;
}

```

Then, assuming that the String variable userChoice has been set according to the user's choice, you can create the selected type of Ball object like this:

```
Ball b = BallFactory.getBallInstance(userChoice);
```

In an actual application, using an enum variable is better than using a String variable to indicate the type of object to be returned.

A class that contains at least one abstract method is called an abstract class and must be declared with the abstract modifier on the class declaration. For example:

```
public abstract class Ball
{
    public abstract int hit(int batSpeed);
}

```

![](bbox=[0.14, 0.76, 0.22, 0.82])

If you omit the abstract modifier from the class declaration, the Java compiler coughs up an error message to remind you that the class must be declared abstract.

An abstract class can't be instantiated. Thus, given the preceding declaration, the following line doesn't compile:

```
Ball b = new Ball(); // error: Ball is abstract
```