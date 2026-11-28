
new, slightly larger array. We finally put the new value in the last spot of the new array, and update our **items** instance variable to use the new, slightly longer array.

```
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Generics
{
    public class PracticeList<T>
    {
        private T[] items;

        public PracticeList()
        {
            items = new T[0];
        }

        public T GetItem(int index)
        {
            return items[index];
        }

        public void Add(T newItem)
        {
            T[] newItems = new T[items.Length + 1];
            for (int index = 0; index < items.Length; index++)
                newItems[index] = items[index];

            newItems[newItems.Length - 1] = newItem;

            items = newItems;
        }
    }
}
```

## Constraints for Type Parameters

For any generic type parameter, you can place constraints or limitations on what types you can actually use for it. For instance, you can state that a generic type must be derived from a particular base class, or that it must implement a particular interface.

While these constraints limit the actual types that can be used in the place of the generic type, it also makes it so that the C# compiler and the CLR know more about the type you are actually using. If the C# compiler can be sure that the generic type will be derived from a particular base class, it knows you can call the methods that belong to that base class.

In short, while constraints limit the types you can use, it gives you a lot more power in what you can actually do with the type parameter.

To specify a constraint, you use the *where* keyword and the colon (":") operator:

```
public class PracticeList<T> where T : IComparable
{
    //...
}
```

Now, since we know that **T** must use the **IComparable** interface, we can use the methods of the **IComparable** interface anywhere we want to throughout the class. Whatever type we ultimately end up supplying for the generic type parameter **T** must implement the **IComparable** interface (though it is OK if it does a lot more than that too). These constraints specify the *minimum* that is needed.

Multiple constraints for a single type can be added by separating them with commas, and if you have multiple generic types, you can specify type constraints for each of them using a new **where** keyword.

```
public class PracticeDictionary<K, V> where K : SomeRandomInterface, SomeBaseClass
    where V : SomeOtherInterface
{
    //...
}
```

You can also specify a parameterless constructor constraint, which requires that the type used has a public parameterless constructor. This is done by adding **new()** as a constraint:

```
public class PracticeList<T> where T : new()
{
    //...
}
```

With this, we know that our type parameter **T** has a parameterless constructor, and we can use that to our advantage:

```
T newObject = new T();
```

Interestingly, you cannot add "parameterful" constructor constraints. (You can't say **where T : new(int)**, or anything like that.)

You can also specify that a type must be a value or reference type with the **struct** or **class** constraint:

```
public class PracticeList<T> where T : class // Must be a reference type.
{
    //...
}
```

Or:

```
public class PracticeList<T> where T : struct // Must be a value type.
{
    //...
}
```

You can also indicate that one type parameter must be derived from another type parameter:

```
public class GenericClass<T, U> where T : U
{
    //...
}
```

## Generic Methods

In addition to generic classes, you can have individual methods that use generics as well. These can be a part of any class or struct, generic or regular. Like with generic classes, this is useful when you want to have a set of methods that are identical, except for the type that it works on. To do this, you simply list the generic type parameters after the method name but before the parentheses like this:

```
public T LoadObject<T>(string fileName) { ... }
```

Like with classes, you can use as many generic type parameters as you want, apply generic constraints, and also use the generic type parameters in the method's parameter list and return type:

```
public T Convert<T, U>(T item) where T : class
{
    // ...
}
```

To use a generic method, you would do the following:

```
Person person = LoadObject<Person>("person1.txt");
```

## Try It Out!

Generics Quiz. Answer the following questions to check your understanding. When you're done, check your answers against the ones below. If you missed something, go back and review the section that talks about it.

- 1. Describe the problem generics address.
- 2. How would you create a list of strings, using the generic List class?
- 3. How do you indicate that a class has a generic type parameter?
- 4. True/False. Generic classes can only have one generic type parameter.
- 5. True/False. Generic type constraints limit what can be used for the generic type.
- 6. True/False. Constraints let you use the methods of the thing you are constraining to.

Answers: (1) Type safety without creating a lot of types that differ only by the types they use. (2) List<string> strings = new List<string>(); (3) In angle brackets by the class name. (4) False. (5) True. (6) True.

## Part 4

## Advanced Topics

We've covered much of the C# language. By this point, you will likely be able to make most of the programs that you'd want to make, and understand most of the code that other people write. But there's still more to learn.

Feel free to keep reading; it is all valuable information. But if you want to go off now and write your own cool programs, and come back and read the chapters in Part 4 as you find a need for them, or as you have time for them, that's fine too.

In Part 4, we'll look topic-by-topic at more advanced features of the C# language, and tackle some common tasks that you will likely need to do before too long. This includes:

- More about namespaces and using directives (Chapter 26).
- More about methods (Chapter 27).
- Reading from and writing to files (Chapter 28).
- Handling errors using exceptions (Chapter 29).
- Delegates (Chapter 30).
- Events (Chapter 31).
- Overloading operators (Chapter 32) and creating indexers (Chapter 33).
- Creating extension methods for existing types (Chapter 34).
- Lambda expressions (Chapter 35) and query expressions (Chapter 36).
- Multi-threading your application (Chapters 37 and 38).
- A quick pass at a few other features in C# that are worth knowing a bit about (Chapter 39).

## Namespaces and Using Directives

- **In a Nutshell**
- Namespaces are simply collections of types that are assigned a name collectively. They are typically collections of related code.
- A type's fully qualified name is the combination of the namespace name and the type name. You can always use a type's fully qualified name.
- using directives tell the compiler that it should look in a particular namespace if it finds a name that is not fully qualified.
- Name collisions are when the compiler is aware of two different types with the same name. They can be resolved by either using fully qualified names or by using an alias.
- A using static directive can be added for any static class, allowing you to use the method without needing the class name: using static System.Console; and later: WriteLine(x);

Back in Chapter 3, when we made our Hello World program, we first saw using directives and the namespace keyword. At the time, I mentioned that there's more to understanding these two closely related concepts, but that it was a discussion for another day. That day has finally come!

In this chapter, we'll take a look at what a namespace is, and look in-depth at the use of type names, spread throughout your program. We'll then look at what using directives actually do. All of this will give you a much better idea of what is going on with these two important parts of your code.

## Namespaces

In a program, it is possible to have two types with the exact same name. Consider this: How many Point classes do you think exist out there in the world? Lots.
