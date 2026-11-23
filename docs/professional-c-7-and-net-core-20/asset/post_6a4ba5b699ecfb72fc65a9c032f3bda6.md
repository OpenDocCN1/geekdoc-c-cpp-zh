
Passing a BitVector32.Section to the indexer of the BitVector32 returns an int just mapped to the section of the bit vector. As shown next, the extension method, ToBinaryString, returns a string representation of the int number:

```
Console.WriteLine("Section A: {bits2[sectionA].ToBinaryString()}");
Console.WriteLine("Section B: {bits2[sectionB].ToBinaryString()}");
Console.WriteLine("Section C: {bits2[sectionC].ToBinaryString()}");
Console.WriteLine("Section D: {bits2[sectionD].ToBinaryString()}");
Console.WriteLine("Section E: {bits2[sectionE].ToBinaryString()}");
Console.WriteLine("Section F: {bits2[sectionF].ToBinaryString()}");
```

The method ToBinaryString receives the bits in an integer and returns a string representation containing 0 and 1. With the implementation, the Convert.ToString method is used to create a binary representation using the toBase parameter value 2. With the AddSeparators extension method, after every four bits a separator character is inserted with the help of the string.Join method to combine an array to a string, and LINQ methods. LINQ is covered in the next chapter in detail (code file BitVectorSample/BinaryExtensions.cs):

```
public static class BinaryExtensions
{
    public static string AddSeparators(this string number) =>
        number.Length == 4 ? number :
        Enumerable.Range(0, number.Length / 4)
        .Select(i => number.Substring(i * 4, 4)).ToArray();
    public static string ToBinaryString(this int number) =>
        Convert.ToString(number, toBase: 2).AddSeparators();
}
```

The result displays the bit representation of sections A to F, which you can now verify with the value that was passed into the bit vector:

- Section A: 1101 1101 1111
- Section B: 1001 1100
- Section C: 1011
- Section D: 1
- Section E: 111
- Section F: 1

## OBSERVABLE COLLECTIONS

In case you need information when items in the collection are removed or added, you can use the ObservableCollection<T> class. This class originally was defined for WPF so that the UI is informed about collection changes. It’s now used with Universal Windows Apps the same way. The namespace of this class is System.Collections.ObjectModel.

ObservableCollection<T> derives from the base class Collection<T> that can be used to create custom collections and it uses List<T> internally. From the base class, the virtual methods SetItem and RemoveItem are overridden to fire the CollectionChanged event. Clients of this class can register to this event by using the interface INotifyCollectionChanged.

The ObservableCollectionSample makes use of the following namespaces:

- System
- System.Collections.ObjectModel
- System.Collections.Specialized

This example demonstrates using an `ObservableCollection<string>` where the method `Data_CollectionChanged` is registered to the `CollectionChanged` event. Two items are added to the end—one item is inserted, and one item is removed (code file `ObservableCollectionSample/Program.cs`):

```
var data = new ObservableCollection<string>();
data.CollectionChanged += Data_CollectionChanged;
data.Add("One");
data.Add("Two");
data.Insert(1, "Three");
data.Remove("One");
```

The method `Data_CollectionChanged` receives `NotifyCollectionChangedEventArgs` containing information about changes to the collection. The `Action` property provides information if an item was added or removed. With removed items, the `OldItems` property is set and lists the removed items. With added items, the `NewItems` property is set and lists the new items:

```
public static void Data_CollectionChanged(object sender,
    NotifyCollectionChangedEventArgs e)
{
    Console.WriteLine($"action: {e.Action.ToString()}");
    if (e.OldItems != null)
    {
        Console.WriteLine($"starting index for old item(s): {e.OldStartingIndex}");
        Console.WriteLine("old item(s):");
        foreach (var item in e.OldItems)
        {
            Console.WriteLine(item);
        }
    }
    if (e.NewItems != null)
    {
        Console.WriteLine($"starting index for new item(s): {e.NewStartingIndex}");
        Console.WriteLine("new item(s):");
        foreach (var item in e.NewItems)
        {
            Console.WriteLine(item);
        }
    }
    Console.WriteLine();
}
```

Running the application results in the following output. First the items `One` and `Two` are added to the collection, and thus the `Add` action is shown with the index `0` and `1`. The third item, `Three`, is inserted on position `1` so it shows the action `Add` with index `1`. Finally, the item `One` is removed as shown with the action `Remove` and index `0`:

```
Remove and Add:
action: Add
starting index for new item(s): 0
new item(s):
One
action: Add
starting index for new item(s): 1
new item(s):
Two
action: Add
starting index for new item(s): 1
new item(s):
Three
action: Remove
starting index for old item(s): 0
old item(s):
One
```

## IMMUTABLE COLLECTIONS

If an object can change its state, it is hard to use it from multiple simultaneously running tasks. Synchronization is necessary with these collections. If an object cannot change state, it’s a lot easier to use it from multiple threads. An object that can’t change is an immutable object. Collections that cannot be changed are immutable collections.

> NOTE The topics of using multiple tasks and threads and programming with asynchronous methods are explained in detail in Chapter 15, “Asynchronous Programming,” and Chapter 21, “Tasks and Parallel Programming.”

Comparing read-only collections that have been discussed in the previous chapter with immutable collections, there’s a big difference: read-only collections make use of an interface to mutable collections. Using this interface, the collection cannot be changed. However, if someone still has a reference to the mutable collection, it still can be changed. With immutable collections, nobody can change this collection.

The ImmutableCollectionSample makes use of the following namespaces:

- System
- System.Collections.Generic
- System.Collections.Immutable

Let’s start with a simple immutable string array. You can create the array with the static Create method as shown. The Create method is overloaded where other variants of this method allow passing any number of elements. Pay attention that two different types are used here: the non-generic ImmutableArray class with the static Create method and the generic ImmutableArray struct that is returned from the Create method. In the following code snippet an empty array is created (code file ImmutableCollectionSample/Program.cs):

```
ImmutableArray<string> a1 = ImmutableArray.Create<string>();
```

An empty array is not very useful. The ImmutableArray<T> type offers an Add method to add elements. However, contrary to other collection classes, the Add method does not change the immutable collection itself. Instead, a new immutable collection is returned. So, after the call of the Add method, a1 is still an empty collection, and a2 is an immutable collection with one element. The Add method returns the new immutable collection:

```
ImmutableArray<string> a2 = a1.Add("Williams");
```

With this, it is possible to use this API in a fluent way and invoke one Add method after the other. The variable a3 now references an immutable collection containing four elements:

```
ImmutableArray<string> a3 = a2.Add("Ferrari").Add("Mercedes").Add("Red Bull Racing");
```

With each of these stages using the immutable array, the complete collections are not copied with every step. Instead, the immutable types make use of shared state and only copy the collection when it’s necessary.

However, it’s even more efficient to first fill the collection and then make it an immutable array. When some manipulation needs to take place, you can again use a mutable collection. A builder class offered by the immutable types helps with that.

To see this in action, first an Account class is created that is put into the collection. This type itself is immutable and cannot be changed by using read-only auto properties (code file ImmutableCollectionSample/Account.cs):

```
public class Account
{
    public Account(string name, decimal amount)
    {
        Name = name;
        Amount = amount;
    }
    public string Name { get; }
    public decimal Amount { get; }
}
```

Next a List<Account> collection is created and filled with sample accounts (code file ImmutableCollectionSample/Program.cs):

```
var accounts = new List<Account>() {
    new Account("Scrooge McDuck", 667377678765m),
    new Account("Donald Duck", -200m),
    new Account("Ludwig von Drake", 20000m)
};
```

From the accounts collection, an immutable collection can be created with the extension method ToImmutableList(). This extension method is available as soon as the namespace System.Collections.Immutable is opened.

```
ImmutableList<Account> immutableAccounts = accounts.ToImmutableList();
```

The variable immutableAccounts can be enumerated like other collections. It just cannot be changed:

```
foreach (var account in immutableAccounts)
{
    Console.WriteLine($"'{account.Name}' {account.Amount}");
}
```

Instead of using the foreach statement to iterate immutable lists, you can use the ForEach method that is defined with ImmutableList<T>. This method requires an Action<T> delegate as parameter and thus a lambda expression can be assigned:

```
immutableAccounts.ForEach(a => Console.WriteLine($"'{a.Name}' {a.Amount}"));
```

Working with these collections, methods like Contains, FindAll, FindLast, IndexOf, and others are available. Because these methods are like the methods from other collection classes discussed in Chapter 10, they are not explicitly shown here.

In case you need to change the content for immutable collections, the collections offer methods like Add, AddRange, Remove, RemoveAt, RemoveRange, Replace, and Sort. These methods are very different from normal collection classes as the immutable collection that is used to invoke the methods is never changed, but these methods return a new immutable collection.

## Using Builders with Immutable Collections

Creating new immutable collections from existing ones can be done easily with the mentioned Add, Remove, and Replace methods. However, this is not very efficient if you need to do multiple changes such as adding and removing elements for the new collection. For creating new immutable collections by doing more changes, you can create a builder.
