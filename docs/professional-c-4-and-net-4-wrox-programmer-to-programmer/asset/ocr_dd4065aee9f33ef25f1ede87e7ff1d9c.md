The method IntToBinaryString() receives the bits in an integer and returns a string representation containing 0 and 1. With the implementation, 32 bits of the integer are iterated through. In the iteration, if the bit is set, 1 is appended to the StringBuilder; otherwise, 0 is appended. Within the loop, a bit shift happens to check if the next bit is set.

```
static string IntToBinaryString(int bits, bool removeTrailingZero)
{
    var sb = new StringBuilder(32);
    for (int i = 0; i < 32; i++)
    {
        if ((bits & 0x80000000) != 0)
        {
            sb.Append("1");
        }
        else
        {
            sb.Append("0");
        }
        bits = bits << 1;
    }
    string s = sb.ToString();
    if (removeTrailingZero)
    {
        return s.TrimStart('0');
    }
    else
    {
        return s;
    }
}
```

The result displays the bit representation of sections A to F, which you can now verify with the value that was passed into the bit vector:

+   Section A: 10111101111
+   Section B: 10111100
+   Section C: 1010
+   Section D: 110
+   Section E: 11
+   Section F: 1

# CONCURRENT COLLECTIONS

.NET 4 contains the new namespace System.Collections.Concurrent with several new thread-safe collection classes. Thread-safe collections are guarded from multiple threads accessing the collections in conflicting ways.

For thread-safe access of collections the interface IProducerConsumerCollection<T> is defined. The most important methods of this interface are TryAdd() and TryTake(). TryAdd() tries to add an item to the collection, but this might fail if the collection is locked from adding items. To give this information, the method returns a Boolean value to inform about success or failure. TryTake() works the same way to inform the caller about success or failure and returns on success an item from the collection. The following list shows classes from the System.Collections.Concurrent namespace and its functionality:

+   ConcurrentQueue<T> — This collection class is implemented with a lock-free algorithm and uses 32 item arrays that are combined in a linked list internally. Methods to access the elements of the queue are Enqueue(), TryDequeue(), and TryPeek(). The naming of these methods is very similar to the methods of Queue<T> that you know already, with the difference to the Try prefix where the method call might fail.