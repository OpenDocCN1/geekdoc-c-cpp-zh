A static method does not have access to instance variables, nor can it invoke instance methods.

# Static Classes

You can also apply the **static** keyword to a class. If you do this, then it can't contain any instance variables or methods. Everything inside it must be **static**. Furthermore, if a class is **static**, then you can't create an instance of it either. The compiler will enforce all of this. The **Console**, **Convert**, and **Math** classes are all static classes. In this sense, static classes are simply a way to group a related collection of utility code.

# Static Constructors

While far less useful than some of the other static things we've talked about, it is also possible to make a **static constructor**. While normal constructors are meant to get a brand new instance into a valid starting state, a **static** constructor is meant to get the class as a whole into a valid starting state. This largely only applies in cases where you have a bunch of **static** class variables that need to be initialized. (Note that you can only have one static constructor in a class.) Here is an example:

```
public class Something
{
    public static int sharedNumber;

    static Something()
    {
        sharedNumber = 3;
    }
}
```

When your class is first used, the CLR runtime that is executing your code will pause for a second and look to see if a class has a **static** constructor. If it does, it will run it (once and never again during the application's lifetime).

# Using Our Class

Now that we've created a **Book** class and walked through some of the nuances of creating a class, we should also look at how to actually use our new class. We saw some of this in the last chapter. Our **Book** class is used similarly to the **Random** class we saw there. In our **Main** method, you can create an instance of your **Book** class, and work with it like this:

```
Book book = new Book("Harry Potter", "J.K. Rowling");

// Changed my mind. Let's use the full name.
book.SetTitle("Harry Potter and the Half-Blood Prince.");

// Now I forgot. What was the title again?
Console.WriteLine(book.GetTitle());
```

This is a simple, almost trivial example, but it grows and expands from here. We can use our newly created class like any other type of data. We can create a new instance any time we need to represent a new book in our system. For any instance, we can call its methods to make requests and interact with it.

Our system will begin to grow. More class definitions will define additional pieces of the larger system. Instances of the different classes can be combined together to form a cohesive whole, where each class and each instance is only concerned with a tiny piece of the complete puzzle.

# The ‘internal’ Access Modifier

In addition to making things public and private, we can also make things have an "internal" accessibility level by applying the **internal** access modifier. The **internal** modifier is similar to **public**. It means it can