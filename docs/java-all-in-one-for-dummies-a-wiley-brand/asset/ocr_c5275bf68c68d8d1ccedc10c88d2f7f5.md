Then you create an instance of the Actor class by calling this constructor:

```
Actor a = new Actor("Arnold", "Schwarzenegger");
```

A new Actor object for Arnold Schwarzenegger is created.

Like methods, constructors can be overloaded. In other words, you can provide more than one constructor for a class, provided that each constructor has a unique signature. Here's another constructor for the Actor class:

```
public Actor(String first, String last, boolean good)
{
   firstName = first;
   lastName = last;
   goodActor = good;
}
```

This constructor lets you create an Actor object with information besides the actor's name:

```
Actor a = new Actor("Arnold", "Schwarzenegger", false);
```

# Creating default constructors

> I grew up watching Dragnet. I can still hear Joe Friday reading some thug his rights: “You have the right to an attorney during questioning. If you desire an attorney and cannot afford one, an attorney will be appointed to you free of charge.”

Java constructors are like that. Every class has a right to a constructor. If you don’t provide a constructor, Java appoints one for you, free of charge. This free constructor is called the default constructor. It doesn’t accept any parameters and doesn’t do anything, but it does allow your class to be instantiated.

Thus, the following two classes are identical:

```
public Class1
{
   public Class1() { }
}
```

```
public Class1 { }
```