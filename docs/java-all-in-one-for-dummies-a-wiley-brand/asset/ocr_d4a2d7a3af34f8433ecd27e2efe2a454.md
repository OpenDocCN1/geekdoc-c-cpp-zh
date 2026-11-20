Here, when you call the play method of a Chess object, the game announces that it gives up. (I was going to provide a complete implementation of an actual chess game program for this example, but it would have made this chapter about 600 pages long. So I opted for the simpler version here.)

Note that to override a method, three conditions have to be met:

+   - The class must extend the class that defines the method you want to override.
+   - The method must be declared in the base class with `public` access. You can't override a `private` method.
+   - The method in the subclass must have the same signature as the method in the base class. In other words, the name of the method and the parameter types must be the same.

# Protecting Your Members

You're already familiar with the `public` and `private` keywords, which are used to indicate whether class members are visible outside the class or not. When you inherit a class, all the `public` members of the superclass are available to the subclass, but the private members aren't. They do become part of the derived class, but you can't access them directly in the derived class.

Java provides a third visibility option that's useful when you create subclasses: `protected`. A member with protected visibility is available to subclasses but not to other classes. Consider this example:

```
public class Ball
{
    private double weight;
    protected double getWeight()
    {
        return this.weight;
    }
    protected void setWeight(double weight)
    {
        this.weight = weight;
    }
}

public class BaseBall extends Ball
{
    public BaseBall()
    {
        setWeight(5.125);
    }
}
```