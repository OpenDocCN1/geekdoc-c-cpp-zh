Here the getSelectionModel method is called to get a TreeSelectionModel object that determines how the user can select nodes in the tree. This class provides a method named setSelectionMode that lets you set the selection mode. To limit the tree to a single node selection, you must pass this method the TreeSelectionModel.SINGLE_TREE_SELECTION field. (I think Oracle could have saved us all a lot of work by providing setSingleTreeSelection method for the JTree class, but nobody asked me.)

You can control the size of the tree component by calling the setVisibleRowCount method, as in this example:

```
tree1.setVisibleRowCount(12);
```

Here the tree is just large enough to show 12 rows at a time.

Finally, you add the tree component to a scroll pane so that the user can scroll the tree if it doesn't fit in the space provided. Then you should add the scroll pane to a panel that is in turn added to the frame, like this:

```
JScrollPane scroll = new JScrollPane(tree1);
panel.add(scroll);
```

That's it! Now the tree component looks like Figure 4-4 earlier in this chapter.

# Getting the selected node

The easiest way to determine the currently selected node in a tree control is to call the getLastSelectedPathComponent method. This method returns an object, so you want to cast it to the correct type, as in this example:

```
Object o = tree1.getLastSelectedPathComponent();
DefaultMutableTreeNode show = (DefaultMutableTreeNode) o;
```

Here the selected node is retrieved and stored in the Object variable o. Then it's cast to a DefaultMutableTreeNode object.

You can use this method in an action event listener to retrieve the selected node when the user clicks a button. But what if your program must respond immediately when the user selects a node? To do that, you need to install a listener to listen for tree selection events.

The frame shown in Figure 4-4 earlier in this chapter has a label below the list box. The listener updates this label with the title of the selected show whenever the user selects a show in the tree.

To create a tree selection listener, you provide a class that implements the TreeSelectionListener interface. This interface provides a single method named valueChanged, which receives a TreeSelectionEvent