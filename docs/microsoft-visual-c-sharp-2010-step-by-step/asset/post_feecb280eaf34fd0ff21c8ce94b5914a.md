
- 2. On the Project menu, click **Add Reference**. In the **Add Reference** dialog box, click the **Browse** tab. Move to the folder Microsoft Press\\Visual CSharp Step By Step\\Chapter 18\\BinaryTree\\BinaryTree\\bin\\Debug, click **BinaryTree.dll**, and then click **OK**.

The **BinaryTree** assembly is added to the list of references shown in **Solution Explorer**.

- 3. In the **Code and Text Editor** window displaying the **Program.cs** file, add the following directive to the top of the Program.cs file:

```
using BinaryTree;
```

This namespace contains the **Tree<TItem>** class.

- 4. Add a method called **InsertIntoTree** to the **Program** class after the **Main** method. This should be a **static** method that takes a **Tree<TItem>** variable and a **params** array of **TItem** elements called **data**.

The method definition should look like this:

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data)
{
}
```

> **Tip** An alternative way of implementing this method is to create an extension method of the **Tree<TItem>** class by prefixing the **Tree<TItem>** parameter with the **this** keyword and defining the **InsertIntoTree** method in a static class, like this:
> 
> ```csharp
> public static class TreeMethods
> {
>     public static void InsertIntoTree<TItem>(this Tree<TItem> tree,
>         params TItem[] data)
>     {
>         ...
>     }
>     ...
> }
> ```
> 
> The principal advantage of this approach is that you can invoke the **InsertIntoTree** method directly on a **Tree<TItem>** object rather than pass the **Tree<TItem>** in as a parameter. However, for this exercise, we will keep things simple.

- 5. The **TItem** type used for the elements being inserted into the binary tree must implement the **IComparable<TItem>** interface. Modify the definition of the **InsertIntoTree** method and add the appropriate **where** clause, as shown in bold type in the following code:

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
}
```

- 6. Add the following statements shown in bold type to the InsertIntoTree method. These statements check to make sure that the user has actually passed some parameters into the method (the data array might be empty), and then they iterate through the params list, adding each item to the tree by using the Insert method. The tree is passed back as the return value:

```
static void InsertIntoTree<TItem>(Tree<TItem> tree, params TItem[] data) where TItem : IComparable<TItem>
{
    if (data.Length == 0)
        throw new ArgumentException("Must provide at least one data value");
    foreach (TItem datum in data)
    {
        tree.Insert(datum);
    }
}
```

## Test the InsertIntoTree method

- 1. In the Main method of the Program class, add the following statements shown in bold type that create a new Tree for holding character data, populate it with some sample data by using the InsertIntoTree method, and then display it by using the WalkTree method of Tree:

```
static void Main(string[] args)
{
    Tree<char> charTree = new Tree<char>('M');
    InsertIntoTree<char>(charTree, 'X', 'A', 'M', 'Z', 'Z', 'N');
    charTree.WalkTree();
}
```

- 2. On the Build menu, click Build Solution. Verify that the solution compiles, and correct any errors if necessary.

- 3. On the Debug menu, click Start Without Debugging.

The program runs and displays the character values in the following order:
A, M, M, N, X, Z, Z

- 4. Press the Enter key to return to Visual Studio 2010.

## Variance and Generic Interfaces

In Chapter 8, you learned that you can use the object type to hold a value or reference of any other type. For example, the following code is completely legal:

```
string myString = "Hello";
object myObject = myString;
```

Remember that in inheritance terms, the String class is derived from the Object class, so all strings are objects.

Now consider the following generic interface and class:

```
interface IWrapper<T>
{
    void SetData(T data);
    T GetData();
}
```

```
class Wrapper<T> : IWrapper<T>
{
    private T storedData;
    void IWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }
    T IWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

The Wrapper<T> class provides a simple wrapper around a specified type. The IWrapper interface defines the SetData method that the Wrapper<T> class implements to store the data, and the GetData method that the Wrapper<T> class implements to retrieve the data. You can create an instance of this class and use it to wrap a string like this:

```
Wrapper<string> stringWrapper = new Wrapper<string>();
IWrapper<string> storedStringWrapper = stringWrapper;
storedStringWrapper.SetData("Hello");
Console.WriteLine("Stored value is \"{0}\"", storedStringWrapper.GetData());
```

The code creates an instance of the Wrapper<string> type. It references the object through the IWrapper<string> interface to call the SetData method. (The Wrapper<T> type implements its interfaces explicitly, so you must call the methods through an appropriate interface reference.) The code also calls the GetData method through the IWrapper<string> interface. If you run this code, it outputs the message “Stored value is Hello”.

Now look at the following line of code:

```
IWrapper<object> storedObjectWrapper = stringWrapper;
```

This statement is similar to the one that creates the IWrapper<string> reference in the previous code example, the difference being that the type parameter is object rather than string. Is this code legal? Remember that all strings are objects (you can assign a string value to an object reference, as shown earlier), so in theory this statement looks promising.

However, if you try it, the statement will fail to compile with the message "Cannot implicitly convert type 'Wrapper<string>' to 'Wrapper<object>'."

You can try an explicit cast such as this:

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
```

This code compiles, but will fail at runtime with an InvalidCastException exception. The problem is that although all strings are objects, the converse is not true. If this statement was allowed, you could write code like this, which ultimately attempts to store a Circle object in a string field:

```
IWrapper<object> storedObjectWrapper = (IWrapper<object>)stringWrapper;
Circle myCircle = new Circle();
storedObjectWrapper.SetData(myCircle);
```

The IWrapper<T> interface is said to be invariant. You cannot assign an IWrapper<A> object to a reference of type IWrapper<B>, even if type A is derived from type B. By default, C# implements this restriction to ensure the type-safety of your code.

## Covariant Interfaces

Suppose you defined the IStoreWrapper<T> and IRetrieveWrapper<T> interfaces shown next in place of IWrapper<T> and implemented these interfaces in the Wrapper<T> class, like this:

```
interface IStoreWrapper<T>
{
    void SetData(T data);
}
```

```
interface IRetrieveWrapper<T>
{
    T GetData();
}
```

```
class Wrapper<T> : IStoreWrapper<T>, IRetrieveWrapper<T>
{
    private T storedData;

    void IStoreWrapper<T>.SetData(T data)
    {
        this.storedData = data;
    }

    T IRetrieveWrapper<T>.GetData()
    {
        return this.storedData;
    }
}
```

Functionally, the `Wrapper<T>` class is the same as before, except that you access the `SetData` and `GetData` methods through different interfaces:

```
Wrapper<string> stringwrapper = new Wrapper<string>();
IStoreWrapper<string> storedStringWrapper = stringwrapper;
storedStringWrapper.SetData("Hello");
IRetrieveWrapper<string> retrievedStringWrapper = stringwrapper;
Console.WriteLine("Stored value is {0}", retrievedStringWrapper.GetData());
```

Now, is the following code legal?

```
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

The quick answer is “no”, and it fails to compile with the same error as before. But if you think about it, although the `C#` compiler has deemed that this statement is not type-safe, the reasons for assuming this are no longer valid. The `IRetrieveWrapper<T>` interface allows you to read the data held in the `IWrapper<T>` object by using the `GetData` method, and it does not provide any way to change the data. In situations such as this where the type parameter occurs only as the return value of the methods in a generic interface, you can inform the compiler that some implicit conversions are legal and that it does not have to enforce strict type-safety. You do this by specifying the `out` keyword when you declare the type parameter, like this:

```
interface IRetrieveWrapper<out T>
{
    T GetData();
}
```

This feature is called covariance. You can assign an `IRetrieveWrapper<A>` object to an `IRetrieveWrapper<B>` reference as long as there is a valid conversion from type `A` to type `B`, or type `A` derives from type `B`. The following code now compiles and runs as expected:

```
// string derives from object, so this is now legal
IRetrieveWrapper<object> retrievedObjectWrapper = stringwrapper;
```

You can specify the `out` qualifier with a type parameter only if the type parameter occurs as the return type of methods. If you use the type parameter to specify the type of any method parameters, the `out` qualifier is illegal and your code will not compile. Also, covariance works only with reference types. This is because value types cannot form inheritance hierarchies.

The following code will not compile because `int` is a value type:

```
Wrapper<int> intwrapper = new Wrapper<int>();
IStoreWrapper<int> storedIntWrapper = intwrapper; // this is legal
...
// the following statement is not legal - ints are not objects
IRetrieveWrapper<object> retrievedObjectWrapper = intwrapper;
```

Several of the interfaces defined by the .NET Framework exhibit covariance, including the `IEnumerable<T>` interface that you will meet in Chapter 19, “Enumerating Collections.”
