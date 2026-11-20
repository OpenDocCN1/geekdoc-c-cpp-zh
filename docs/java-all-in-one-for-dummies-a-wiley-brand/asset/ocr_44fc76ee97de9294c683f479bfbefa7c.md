# Creating a JTree component

You use the JTree class to create a tree component that displays the nodes of a tree. Table 4-6 shows the key constructors and methods of this class.

| Constructor | Description |
|---|---|
| void JTree() | Creates an empty tree (not very useful, if you ask me.) |
| void JTree(TreeNode root) | Creates a tree that displays the tree that starts at the specified node. |
| Method | Description |
| void addTreeSelectionListener(TreeSelectionListener listener) | Adds the specified listener to listen for tree-selection events. |
| Object getLastSelectedPathComponent() | Gets the node that is currently selected. |
| TreeSelectionModel getSelectionModel() | Gets the selection model for the tree. See this section for what you can do with the TreeSelectionModel object. |
| void setVisibleRowCount(int count) | Sets the number of rows visible in the display. |

The first step in creating a JTree component is declaring a JTree variable as a class instance variable so that you can access the constructor and other methods, as follows:

```
JTree tree1;
```

Then, in the frame constructor, you call the JTree constructor to create the tree component, passing the root node of the tree you want to display as a parameter.

```
tree1 = new JTree(root);
```

By default, the user is allowed to select multiple nodes from the tree. To restrict the user to a single selection, use this strange incantation:

```
tree1.getSelectionModel().setSelectionMode(
TreeSelectionModel.SINGLE_TREE_SELECTION);
```