```
public Queue(int size)
{
    if (size > 0)
    {
        this.data = new int[size];
    }
    else
    {
        throw new ArgumentOutOfRangeException("size", "Must be greater than zero");
    }
}
```

```
public void Enqueue(int item)
{
    if (this.numElements == this.data.Length)
    {
        throw new Exception("Queue full");
    }
    this.data[this.head] = item;
    this.head++;
    this.head %= this.data.Length;
    this.numElements++;
}
```

```
public int Dequeue()
{
    if (this.numElements == 0)
    {
        throw new Exception("Queue empty");
    }
    int queueItem = this.data[this.tail];
    this.tail++;
    this.tail %= this.data.Length;
    this.numElements--;
    return queueItem;
}
```

This class uses an array to provide a circular buffer for holding the data. The size of this array is specified by the constructor. An application uses the Enqueue method to add an item to the queue and the Dequeue method to pull an item from the queue. The private head and tail fields keep track of where to insert an item into the array and where to retrieve an item from the array. The numElements field indicates how many items are in the array. The Enqueue and Dequeue methods use these fields to determine where to store or retrieve an item and perform some rudimentary error checking.

An application can create a Queue object and call these methods, as shown in the code example that follows. Notice that the items are dequeued in the same order in which they are enqueued:

```
Queue queue = new Queue(); // Create a new Queue
queue.Enqueue(100);
queue.Enqueue(-25);
queue.Enqueue(33);
Console.WriteLine(S"{queue.Dequeue()}"); // Displays 100
Console.WriteLine(S"{queue.Dequeue()}"); // Displays -25
Console.WriteLine(S"{queue.Dequeue()}"); // Displays 33
```