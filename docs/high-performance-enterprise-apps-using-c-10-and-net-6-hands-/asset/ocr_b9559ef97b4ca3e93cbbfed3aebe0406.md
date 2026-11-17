```
hashCompare.Add("ONE", "Summer");
hashCompare.Add("TWO", "Autumn");
hashCompare.Add("THREE", "Winter");
hashCompare.Add("FOUR", "Spring");
// Search for a key in both Hashtables
Console.WriteLine("ONE is in hashNormal: {0}",
    hashNormal.ContainsKey("one"));
Console.WriteLine("ONE is in hashCompare: {0}",
    hashCompare.ContainsKey("one"));
}
}
```

We create two Hashtables and store the same information in both. Then, we search for a key inside both Hashtables. The results would be false and true, respectively. The reason for this is that the first Hashtable expects a key with the exact case, whereas the second ignores the casing of the key being searched for and returns true.

# Queue

An example of how to store items in a queue and access them is as follows:

```
using System;
using System.Collections;
public class Queue_Ex {
public static void Main() {
Queue qQueue = new Queue(); ////Create and initialize a
new Queue
qQueue.Enqueue("Summer");
qQueue.Enqueue("Autumn");
qQueue.Enqueue("Winter");
qQueue.Enqueue("Spring");
DisplayValues(qQueue);
}
public static void DisplayValues(IEnumerable tmpQue) {
foreach (Object obj in tmpQue)
Console.Write("{0}", obj);
Console.WriteLine();
}
}
```