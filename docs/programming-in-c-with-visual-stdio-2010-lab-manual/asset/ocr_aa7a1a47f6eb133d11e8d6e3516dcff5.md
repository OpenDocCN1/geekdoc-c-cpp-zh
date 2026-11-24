+   b. Set the RightTree property to null.

+   c. Set the NodeData property to the default value for a TItem object.

Your code should resemble the following code example:

```
public void Clear()
{
    LeftTree = null;
    RightTree = null;
    NodeData = default(TItem);
}
```

+   7. Locate the Contains method. This method accepts a TItem parameter, item, and returns a Boolean value.

This method should iterate through the tree and return a Boolean value that indicates whether a node that matches the value of the item parameter exists in the tree. Currently, the method throws a NotImplementedException exception.

+   8. Replace the code in the Contains method with code to perform the following actions:

+   a. If the value of the NodeData property is the same as the value of the item parameter, return true.

+   b. If the value of the NodeData property is greater than the value of the item parameter, and if the LeftTree property is not null, return the result of a recursive call to the LeftTree.Contains method, passing the item parameter to the Contains method.

+   c. If the value of the NodeData property is less than the value of the item parameter, and if the RightTree property is not null, return the result of a recursive call to the RightTree.Contains method, passing the item parameter to the Contains method.

+   d. At the end of the method, return false.

Your code should resemble the following code example.

```
public bool Contains(TItem item)
{
    if (NodeData.CompareTo(item) == 0)
    {
        return true;
    }

    if (NodeData.CompareTo(item) > 0)
```