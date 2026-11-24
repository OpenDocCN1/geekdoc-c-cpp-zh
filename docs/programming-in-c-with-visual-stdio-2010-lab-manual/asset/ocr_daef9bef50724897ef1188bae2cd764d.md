+   11. After the RemoveNodeWithChildren method, add the CopyNodeToThis method, as the following code example shows. The RemoveNodeWithChildren method calls this method to copy another node's property values into the current node. You can either type this code manually or use the Mod12CopyNodeToThis code snippet.

```
private void CopyNodeToThis(Tree<TItem> node)
{
    this.NodeData = node.NodeData;
    this.LeftTree = node.LeftTree;
    this.RightTree = node.RightTree;
}
```

+   • To use the code snippet, type Mod12CopyNodeToThis and then press the TAB key twice.

+   12. After the CopyNodeToThis method, add the GetLeftMostDescendant method, as the following code example shows. The RemoveNodeWithChildren method also calls this method to retrieve the leftmost descendant of a tree node. You can either type this code manually or use the Mod12GetLeftMostDescendant code snippet.

```
private Tree<TItem> GetLeftMostDescendant(Tree<TItem> node)
{
    while (node.LeftTree != null)
    {
        node = node.LeftTree;
    }
    return node;
}
```

+   • To use the code snippet, type Mod12GetLeftMostDescendant and then press the TAB key twice.

+   13. Build the solution and correct any errors:

+   • On the Build menu, click Build Solution. Correct any errors.