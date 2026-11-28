```
```
{
    numbers = new int[0];
}

public void AddNumber(int newNumber)
{
    // Add some code in here to make a new array, slightly larger
    // than it already was, and add your number in.
}

public int GetNumber(int index)
{
    return numbers[index];
}
}
```
```

This isn't complete, but you get the idea. You make the class and use the **int** type all over the place.

But now let's say you want a list of **strings**. Isn't it a shame that you can't use your *ListOfNumbers* class, and put **strings** in it?

So what now? Any ideas?

I suppose we could make a very similar class called **ListOfStrings**, right? It would end up looking basically the same as our **ListOfNumbers** class, only with the **string** type instead of the **int** type. In fact, we could go crazy making all sorts of **ListOf...** classes, one for every type imaginable. But that's kind of annoying, because we could have almost a limitless number of those classes. Lists of **ints**, lists of **strings**, lists of lists...

Maybe there's another way. What if we simply made a list of **objects**? Remember how **object** is the base class of everything?

We could create just a simple **List** class that uses the **object** type:

```
```
public class List
{
    private object[] objects;

    public List()
    {
        objects = new object[0];
    }

    public void AddObject(object newObject)
    {
        // Add some code in here to make a new array, slightly larger
        // than it already was, and add your object in.
    }

    public object GetObject(int index)
    {
        return objects[index];
    }
}
```
```

Now we can put any type of object we want in it. We only need to create one class (just the **List** class) for any type of object we want.

This might seem to work at first glance, but it's got a few problems as well. For instance, any time you want to do anything with it, you'll need to cast stuff to the type you're working with. If we have a list has only **strings**, when we want to call the **GetObject** method, we'll need to cast it like this:

```
```
string text3 = (string)list.GetObject(3);
```