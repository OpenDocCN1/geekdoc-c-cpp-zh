The type parameter, T, is replaced with the type you specify when you declare the queue. Additionally, the compiler now has enough information to perform strict type checking when you build the application and can trap any type mismatch errors early.

You should also be aware that this substitution of T for a specified type is not simply a textual replacement mechanism. Instead, the compiler performs a complete semantic substitution so that you can specify any valid type for T. Here are more examples:

```
struct Person
{
    ...
}
...
Queue<int> intQueue = new Queue<int>();
Queue<Person> personQueue = new Queue<Person>();
Queue<Queue<int>> queueQueue = new Queue<Queue<int>>();
```

The first two examples create queues of value types, while the third creates a queue of queues (of ints). For example, for the intQueue variable the compiler also generates the following versions of the Enqueue and Dequeue methods:

```
public void Enqueue(int item );
public int Dequeue();
```

Contrast these definitions with those of the nongeneric Queue class shown in the preceding section. In the methods derived from the generic class, the item parameter to Enqueue is passed as a value type that does not require boxing. Similarly, the value returned by Dequeue is also a value type that does not need to be unboxed.

It is also possible for a generic class to have multiple type parameters. For example, the generic System.Collections.Generic.Dictionary class expects two type parameters: one type for keys and another for the values. The following definition shows how to specify multiple type parameters:

```
public class Dictionary<TKey, TValue>
```

A dictionary provides a collection of key/value pairs. You store values (type TValue) with an associated key (type TKey) and then retrieve them by specifying the key to look up. The Dictionary class provides an indexer that allows you to access items by using array notation. It is defined like this:

```
public virtual TValue this[TKey key ] { get; set; }
```