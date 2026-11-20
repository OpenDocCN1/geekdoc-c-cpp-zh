
For example, suppose you have created the following interface:

```
public interface Playable
{
    void play();
}
```

You then build several classes that implement this interface. Here’s a simple example:

```
class Game implements Playable
{
    public void play()
    {
        System.out.println("Good luck!");
    }
}
```

This is a pretty pointless game, of course; it simply prints the message “Good luck!” whenever the play method is called.

Now suppose that you decide that the Playable interface should have an additional feature — specifically, you want to add the ability to end the game by calling a method named quit.

You’d be tempted to just add the new method to the existing interface, like this:

```
public interface Playable
{
    void play();
    void quit();
}
```

Unfortunately, however, doing so will break the Game class because it doesn’t provide an implementation of the quit method.

You could, of course, modify the Game class by adding an implementation of the quit method. But what if you have written dozens, or even hundreds, of classes that implement Playable? As you can imagine, once an interface has become popular, it becomes nearly impossible to modify.

To alleviate this problem, Java 1.8 introduces a new type of interface method called a default method, which supplies code that will be used as the implementation of the method for any classes that implement the interface but do not themselves provide an implementation for the default method.

Thus, Java 8 allows you to safely add the `quit` method to the `Playable` interface by specifying it as a default method, like this:

```
interface Playable
{
    void play();

    default void quit()
    {
        System.out.println("Sorry, quitting is not allowed.");
    }
}
```

Here the `Playable` interface specifies that if an implementing class does not provide an implementation of the `quit` method, the default method will be used. In this case, the default method simply prints the message "Sorry, quitting is not allowed."

Note that the preceding example won't compile on versions of Java prior to 1.8. If you get an error message when you try to compile an interface that uses the `default` keyword, check your Java version to make sure you're running version 1.8 or later.

Here's a complete example that uses the `Playable` interface and its default method:

```
public class TestLambdaCollection
{
    public static void main(String[] args)
    {
        Game g = new Game();
        g.play();
        g.quit();
    }
}

interface Playable
{
    void play();

    default void quit()
    {
        System.out.println("Sorry, quitting is not allowed.");
    }
}
```

```
class Game implements Playable
{
    public void play()
    {
        System.out.println("Good luck!");
    }
}
```

When you run this program, the following will be displayed on the console:

Good luck!
Sorry, quitting is not allowed.

## Chapter 6: Using the Object and Class Classes

### In This Chapter

- Using the toString method
- Implementing the equals method
- Trying out the clone method
- Understanding the Class class

In this chapter, you find out how to use two classes of the Java API that are important to object-oriented programming:

- The Object class, which every other class inherits — including all the classes in the Java API and any classes you create yourself
- The Class class, which is used to get information about an object’s type

![](img/a7a3ea72276c112c1453bb006c12f3e8_320_0.png)

If I could, I’d plant a huge Technical Stuff icon on this entire chapter. All this stuff is a bit on the technical side, and many Java programmers get by for years without understanding or using it. Still, I recommend that you read this chapter carefully. Even if it all doesn’t sink in, it may help explain why some things in Java don’t work quite the way you think they should, and the information in this chapter may someday help you program your way out of a difficult corner.

### The Mother of All Classes: Object

Object is the mother of all classes. In Java, every class ultimately inherits the Object class. This class provides a set of methods that is available to every Java object.

### Every object is an Object

Any class that doesn’t have an extends clause implicitly inherits Object. Thus you never have to code a class like this:

```
public class Product extends Object...
```

If a subclass has an `extends` clause that specifies a superclass other than `Object`, the class still inherits `Object`. That's because the inheritance hierarchy eventually gets to a superclass that doesn't have an `extends` clause, and that superclass inherits `Object` and passes it down to all its subclasses.

Suppose you have these classes:

```
public class Manager extends SalariedEmployee...
public class SalariedEmployee extends Employee...
public class Employee extends Person...
public class Person...
```

Here the `Manager` class inherits the `Object` class indirectly because it inherits `SalariedEmployee`, which inherits `Employee`, which inherits `Person`, which inherits `Object`.

In Java, creating a class that doesn't inherit `Object` is not possible.

![](img/a7a3ea72276c112c1453bb006c12f3e8_321_0.png)

### Object as a type

If you don't know or care about the type of an object referenced by a variable, you can specify its type as `Object`. The following example is perfectly legal:

```
Object emp = new Employee();
```

You can't do anything useful with the `emp` variable, however, because the compiler doesn't know that it's an `Employee`. If the `Employee` class has a method named `setLastName`, the following code doesn't work:

```
Object emp = new Employee(); // error: won't compile
emp.setLastName("Smith"); // error: won't compile
```

Because `emp` is an `Object`, not an `Employee`, the compiler doesn't know about the `setLastName` method.

Note that you could still cast the object to an `Employee`:

```
Object emp = new Employee();
((Employee)emp).setLastName("Smith"); // this works
```

But what's the point? You may as well make `emp` an `Employee` in the first place.

Declaring a variable, parameter, or return type as `Object` in certain situations, however, does make perfect sense. The Java API provides a set of classes designed to maintain collections of objects. One of the most commonly used of these classes is the ArrayList class, which has a method named add that accepts an Object as a parameter. This method adds the specified object to the collection. Because the parameter type is Object, you can use the ArrayList class to create collections of any type of object. (For more information about the ArrayList class and other collection classes, see Book IV.)

### Methods of the Object class

Table 6-1 lists all the methods of the Object class. Ordinarily, I wouldn’t list all the methods of a class; I’d just list the ones that I think are most useful. Because Object is such an important player in the game of object-oriented programming, however, I thought it best to show you all its capabilities, even though some of them are a bit obscure.

I warned you — this entire chapter should have a Technical Stuff icon.

![](img/a7a3ea72276c112c1453bb006c12f3e8_322_0.png)

| Method | What It Does |
| --- | --- |
| protected Object clone() | Returns a copy of this object. |
| boolean equals(Object obj) | Indicates whether this object is equal to the obj object. |
| protected void finalize() | Is called by the garbage collector when the object is destroyed. |
| Class getClass() | Returns a Class object that represents this object’s runtime class. |
| int hashCode() | Returns this object’s hash code. |
| void notify() | Is used with threaded applications to wake up a thread that’s waiting on this object. |
| void notifyAll() | Is used with threaded applications to wake up all threads that are waiting on this object. |
| String toString() | Returns a String representation of this object. |
| void wait() | Causes this object’s thread to wait until another thread calls notify() or notifyAll. |
| void wait(long timeout) | Is a variation of the basic wait method. |
| void wait(long timeout, int nanos) | Is yet another variation of the wait method. |
