ii. If the value of the item parameter is greater than the value in the NodeData property, and if the RightTree parameter is null, return -1. Otherwise, return the result of a recursive call to the RightTree.IndexOf method, passing the item value to the IndexOf method.

Hint: Use the CompareTo method to compare the value in the item parameter and the value in the NodeData property.

d. At the end of the method, return the value of the local position member. Your code should resemble the following example.

```
public int IndexOf(TItem item)
{
    if (item == null) return -1;

    // Add the index values if they're not already there
    // (this.position == -1)
    this.IndexTree(0);

    // Find the item - searching the tree for a matching Node.
    // (item.CompareTo(this.NodeData) < 0)
    {
        if (this.LeftTree == null)
        {
            return -1;
            return this.LeftTree.IndexOf(item);
        }
        if (item.CompareTo(this.NodeData) > 0)
        {
            if (this.RightTree == null)
            {
                return -1;
            }
            return this.RightTree.IndexOf(item);
        }
    }
    return this.position;
}
```

3. Locate the this indexer.
The this indexer should return the TItem object at the index that the index parameter specifies. Currently, both get and set accessors throw a NotImplementedException exception.