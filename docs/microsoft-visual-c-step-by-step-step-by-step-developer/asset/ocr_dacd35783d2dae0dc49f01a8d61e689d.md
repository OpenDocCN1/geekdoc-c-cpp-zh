+   6. Add the three private variables shown in bold in the following code to the TreeEnumerator<TItem> class:

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    private Tree<TItem> currentData = null!;
    private TItem currentItem = default(TItem)!;
    private Queue<TItem> enumData = null!;
}
```

The currentData variable will be used to hold a reference to the tree being enumerated, and the currentItem variable will hold the value returned by the Current property. You'll populate the enumData queue with the values extracted from the nodes in the tree, and the MoveNext method will return each item from this queue in turn.

> Note The default keyword is explained in the sidebar titled “Initializing a variable defined with a type parameter” later in this section.

+   7. Add a constructor that takes a Tree<TItem> parameter called data to the TreeEnumerator<TItem> class. In the body of the constructor, add the statement shown in bold that initializes the currentData variable to data:

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }
}
```

+   8. Add the following private method shown in bold, called populate, to the TreeEnumerator<TItem> class, immediately after the constructor:

```
class TreeEnumerator<TItem> : IEnumerator<TItem> where TItem : IComparable<TItem>
{
    ...
    public TreeEnumerator(Tree<TItem> data)
    {
        this.currentData = data;
    }

    private void populate(Queue<TItem> enumQueue, Tree<TItem> tree)
    {
        if (tree.LeftTree is not null)
        {
            populate(enumQueue, tree.LeftTree);
        }

        enumQueue.Enqueue(tree.NodeData);

        if (tree.RightTree is not null)
        {

```