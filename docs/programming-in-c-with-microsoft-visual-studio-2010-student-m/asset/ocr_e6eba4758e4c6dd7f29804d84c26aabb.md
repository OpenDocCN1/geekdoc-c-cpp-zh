+   c. A private Queue<TItem> object named enumData, initialized to a null value.

This member holds an internal queue of items that the enumerator will iterate over. You will populate this queue with the items in the Tree object.

Your code should resemble the following code example.

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null;
    private TItem currentItem = default(TItem);
    private Queue<TItem> enumData = null;
}
```

+   2. Add a constructor. The constructor should accept a Tree<TItem> parameter named data, and should initialize the currentData member with the value of this parameter.

Your code should resemble the following code example.

```
class TreeEnumerator<TItem> : IEnumerator<TItem>
where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

# Task 4: Add a method to populate the queue

+   • Below the constructor, add a new private method named Populate. The method should accept a Queue<TItem> parameter named enumQueue, and a Tree<TItem> parameter named tree. It should not return a value. Add code to the method to perform the following actions:

+   a. If the LeftTree property of the tree parameter is not null, recursively call the Populate method, passing the enumQueue and the tree.LeftTree property as parameters to the method.