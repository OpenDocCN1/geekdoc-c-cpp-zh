In this section, I build a tree that lists spinoff shows from three popular television shows of the past:

+   * The Andy Griffith Show, which had two spinoffs: Gomer Pyle, U.S.M.C., and Mayberry R.F.D.
+   * All in the Family, which directly spawned four spinoffs: The Jeffersons, Maude, Gloria, and Archie Bunker's Place. In addition, two of these spinoffs had spinoffs of their own involving the maids. The Jeffersons' maid became the topic of a show called Checking In, and Maude's maid became the main character in Good Times.
+   * Happy Days, which spun off Mork and Mindy, Laverne and Shirley, and Joanie Loves Chachi.

You can take many approaches to building trees, most of which involve some recursive programming. I'm going to avoid recursive programming in this section to keep things simple, but my avoidance means that you'll have to hard-code some of the details of the tree into the program. Most real programs that work with trees need some type of recursive programming to build the tree.

The first step in creating a tree is declaring a DefaultMutableTreeNode variable for each node that isn't a leaf node. For my TV series example, I start with the following code:

```
DefaultMutableTreeModel andy, archie, happy,
george, maude;
```

These variables can be local variables in the frame constructor because after you get the tree set up, you won't need these variables anymore. You see why you don't need variables for the leaf nodes in a moment.

Next, I create the root node:

```
DefaultMutableTreeNode root =
new DefaultMutableTreeNode("Famous Spinoffs");
```

Now, to simplify the task of creating all the other nodes, I create a helper method called makeShow:

```
private DefaultMutableTreeNode makeShow(String title,
    DefaultMutableTreeNode parent)
{
    DefaultMutableTreeNode show;
    show = new DefaultMutableTreeNode(title);
    parent.add(show);
    return show;
}
```