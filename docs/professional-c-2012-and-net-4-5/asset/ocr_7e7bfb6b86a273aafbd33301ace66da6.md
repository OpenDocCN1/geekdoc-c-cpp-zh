| SELECTED STACK<T> MEMBERS | DESCRIPTION |
|---|---|
| Count | Returns the number of items in the stack. |
| Push | Adds an item on top of the stack. |
| Pop | Removes and returns an item from the top of the stack. If the stack is empty, an exception of type InvalidOperationException is thrown. |
| Peek | Returns an item from the top of the stack but does not remove the item. |
| Contains | Checks whether an item is in the stack and returns true if it is. |

In this example, three items are added to the stack with the Push method. With the foreach method, all items are iterated using the IEnumerable interface. The enumerator of the stack does not remove the items; it just returns them item by item (code file StackSample/Program.cs):

```
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
foreach (char item in alphabet)
{
    Console.Write(item);
}
Console.WriteLine();
```

Because the items are read in order from the last item added to the first, the following result is produced:

CBA

Reading the items with the enumerator does not change the state of the items. With the Pop method, every item that is read is also removed from the stack. This way, you can iterate the collection using a while loop and verify the Count property if items still exist:

```
var alphabet = new Stack<char>();
alphabet.Push('A');
alphabet.Push('B');
alphabet.Push('C');
Console.Write("First iteration: ");
foreach (char item in alphabet)
{
    Console.Write(item);
}
Console.WriteLine();
Console.WriteLine("Second iteration: ");
while (alphabet.Count > 0)
{
    Console.Write(alphabet.Pop());
}
Console.WriteLine();
```

The result gives CBA twice, once for each iteration. After the second iteration, the stack is empty because the second iteration used the Pop method: