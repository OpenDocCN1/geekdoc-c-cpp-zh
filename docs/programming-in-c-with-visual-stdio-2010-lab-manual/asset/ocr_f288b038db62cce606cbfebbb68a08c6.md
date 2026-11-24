Your code should resemble the following code example.

```
public Tree(TItem nodeValue)
{
    ...
    this.position = -1;
}
```

+   4. At the beginning of the Add method, add code to set the position member to -1.

Your code should resemble the following code example.

```
public void Add(TItem newItem)
{
    // If we're adding something, the position field will become
    // invalid. Reset position to -1.
    this.position = -1;
    ...
}
```

+   5. In the task list, locate the TODO - Set the position member to -1 task, and then double-click this task.

This task is located in the Remove method.

+   6. Remove the TODO - Set the position member to -1 comment, and then add code to set the position member to -1.

Your code should resemble the following code example.

```
public void Remove(TItem itemToRemove)
{
    ...
    // If we're deleting something, the position field will become
    // invalid. Reset position to -1
    this.position = -1;
    ...
}
```

+   7. In the task list, locate the TODO - Add methods to enable indexing the tree task, and then double-click this task.

This task is located at the end of the Tree class, in the Utility methods code region.

+   8. Delete the TODO - Add methods to enable indexing the tree comment, and then add a method named IndexTree. This method should accept an integer