

```
node *p_right;
};
```

Our node has the ability to store the value as a simple integer, key_value, and contains two child trees called p_left and p_right.

There are a couple of common functions you'll want to perform on binary trees—the main ones are inserting into the tree, searching for a value in the tree, removing a node from the tree, and destroying the tree to free the memory.

```
node* insert (node* p_tree, int key);
node* search (node* p_tree, int key);
void destroyTree (node* p_tree);
node* remove (node* p_tree, int key);
```

## 向树中插入

Let's start with insertion using a recursive algorithm. Recursion really shines on trees because each tree contains two smaller trees, so the whole data structure is itself recursive in nature. (Which it wouldn't be if each tree contained, say, an array or a pointer to a linked list rather than to more trees.)

Our function will take a key and an existing tree (possibly empty) and return a new tree containing the inserted value.

```
node* insert (node *p_tree, int key)
{
    // base case--we have reached an empty tree and need to insert our new
    // node here
    if ( p_tree == NULL )
    {
        node* p_new_tree = new node;
        p_new_tree->p_left = NULL;
        p_new_tree->p_right = NULL;
        p_new_tree->key_value = key;
        return p_new_tree;
    }

    // decide whether to insert into the left subtree or the right subtree
    // depending on the value of the node
    if ( key < p_tree->key_value )
    {
        // build a new tree from p_tree->p_left, but add the key
        // replace the existing p_tree->p_left pointer with a pointer
        // to the new tree. We need to set the p_tree->p_left pointer
        // in case p_tree->p_left is NULL. (If it is not NULL,
        // p_tree->p_left won't actually change but it doesn't hurt to
        // set it.
        p_tree->p_left = insert( p_tree->p_left, key );
    }
    else
    {
        // Insertion into the right is exactly symmetric to insertion
        // into the left
        p_tree->p_right = insert( p_tree->p_right, key );
    }

    return p_tree;
}
```

```
}
```

The basic logic of this algorithm is: if we have an empty tree, create a new one. Otherwise, if the value being inserted is greater than the current node, insert it into the left sub-tree and replace the left sub-tree with the new sub-tree created. Otherwise, insert it into the right sub-tree and do the same replacement.

Let's see this code in action, building an empty tree into a tree with a couple of nodes. If we insert the value 10 into an empty tree (NULL), we immediately hit the base case. The result is a very simple tree:

![](img/e68e8272f74b9dde8e9c983cc672bfec_187_0.png)

With both child trees pointing to NULL.

If we then insert the value 5 into the tree, we will make the call

```
insert( <tree with parent 10>, 5 )
```

Since 5 is less than 10, we'll get a recursive call onto the left sub-tree:

```
insert( NULL, 5 )
insert( <tree with parent 10>, 5 )
```

The call insert( NULL, 5 )

will create a new tree and return it,

![](img/e68e8272f74b9dde8e9c983cc672bfec_187_1.png)

Upon receiving the returned tree, insert ( <tree with parent 10>, 5 ), will link the two trees together. In this case, the left child of 10 was NULL before, so this sets the left child of 10 to be a completely new tree:

![](img/e68e8272f74b9dde8e9c983cc672bfec_187_2.png)

If we now add 7 to the tree, we'll get

```
insert( NULL, 7 )
insert( <tree with parent 5>, 7 )
insert( <tree with parent 10>, 7 )
```

First,

```
insert( NULL, 7 )
```

returns a new tree:

![](img/e68e8272f74b9dde8e9c983cc672bfec_188_0.png)

Then

```
insert( <tree with parent 5>, 7 )
```

links up the sub-tree 7, like this:

![](img/e68e8272f74b9dde8e9c983cc672bfec_188_1.png)

And finally this tree is returned to

```
insert( <tree with parent 10>, 7 )
```

which links it back:

![](img/e68e8272f74b9dde8e9c983cc672bfec_188_2.png)

Since 10 already had a pointer to the node containing 5, re-linking the left child of 10 to the tree with parent 5 isn't strictly necessary, but it removes an extra conditional check from the code to check whether the sub-tree is empty.

## 搜索树

Now let's look at how you'd implement a search of the tree. The basic logic is going to be almost exactly the same as for inserting into a tree—first check the two base cases (have we found the node or are we looking at an tree empty) and then, if we're not on the base case, figure out which sub-tree to search.

```
node *search (node *p_tree, int key)
{
    // if we reach the empty tree, clearly it's not here!
    if ( p_tree == NULL )
    {
        return NULL;
    }
    // else if we find the key, we're done!
    else if ( key == p_tree->key_value )
    {
        return p_tree;
    }
    // otherwise, try looking in either the left or the right sub-tree
    else if ( key < p_tree->key_value )
    {
        return search( p_tree->p_left, key );
    }
    else
    {
        return search( p_tree->p_right, key );
    }
}
```

The search function shown above first checks two base cases: either we're at the end of this branch of the tree, or we've found our key. In either case, we know what to return—NULL for the end of the tree or the tree itself if we've found the key.

If we aren't at a base case, we reduce the problem to that of finding the key in one of the child trees, either the left or the right tree, depending on the value of the key. Notice that each time we make a recursive call when searching for a node we cut the size of the tree roughly in half—just as I said at the beginning of the chapter, where we saw that searching a balanced tree would take time proportional to log2 n which will be far more efficient for a large amount of data when compared with looking through a large linked list or array.

## 销毁树

The destroy_tree function should also be recursive. The algorithm will destroy the two sub-trees at the current node and then delete the current node.

```
void destroy_tree (node *p_tree)
{
    if ( p_tree != NULL )
    {
        destroy_tree ( p_tree->p_left );
        destroy_tree ( p_tree->p_right );
        delete p_tree;
    }
}
```

To help you understand how this works, imagine if you printed out the value of the node right before deleting it:

```
void destroy_tree (node *p_tree)
{
  if ( p_tree != NULL )
  {
    destroy_tree ( p_tree->p_left ) ;
    destroy_tree ( p_tree->p_right ) ;
    cout << "Deleting node: " << p_tree->key_value;
    delete p_tree;
  }
}
```

You'll see that the tree is deleted "bottom up". First the nodes 5 and 8 are deleted; then the node 6. Then the other side of the tree is deleted, 11 and 18; then 14. And finally, once all its children are deleted, 10. The values in the tree don't matter; what is important is where the node is located. Here's a binary tree where instead of putting in the value for each node, I've put in the order in which it will be deleted:

![](img/e68e8272f74b9dde8e9c983cc672bfec_190_0.png)

It can be quite helpful to manually walk through what the code does on a couple of trees. This will make it much clearer.

Deleting from a tree is an example of a recursive algorithm that would not be easy to implement iteratively! You would have to write a loop that could somehow handle dealing with both the left and the right branch of the tree simultaneously! The problem is that you need to be able to delete one sub-tree, while keeping track of the second sub-tree to be deleted—and you need to do that for every single level in the tree. The stack helps you keep your place. The way to visualize it is that each stack frame effectively stores which branch of the tree has already been destroyed:

```
destroy_tree( <sub-tree> )
destroy_tree( <tree> ) - knows whether the sub-tree was the sub-tree to the
left, or the sub-tree to the right
```

Each stack frame knows which parts of the tree need to be destroyed by knowing where in the function to continue execution. When making the first call to destroy_tree, the stack frame tells the program to continue on the second call to destroy_tree. When making that second call, the stack frame tells the program to continue with delete tree. Since each function call has its own stack frame, it keeps track of the entire current state of the tree's destruction, one level of the tree at a time.

The only way to implement this non-recursively would be to have a data structure that kept the equivalent amount of information for us. For example, you could simulate the stack by writing a function that kept a linked list (emulating the stack) of sub-trees that were in the process of being destroyed. This linked list could store which sides of the tree remained to be deleted. Then you could write a loop-based algorithm to add sub-trees into this list and remove them when they were fully destroyed. In other words, recursion allows you to take advantage of the built-in stack data structure rather than having to write your own. As an exercise, I suggest that you try to implement the equivalent non-recursive implementation of destroy_tree; you'll see how much easier it is to express this algorithm without having to build your own stack and gain a much deeper understanding of recursion as a result.

## 从树中移除

The algorithm for removing from a binary tree is more complex. The basic structure is similar to the pattern we've seen before: if we have an empty tree, we're done; if the value being removed is in the left sub-tree, remove the value from the left sub-tree; if the value being removed is in the right sub-tree, remove the value from the right sub-tree. If we find the value, remove it.

```
node* remove (node* p_tree, int key)
{
    if ( p_tree == NULL )
    {
        return NULL;
    }
    if ( p_tree->key_value == key )
    {
        // what to do?
    }
    else if ( key < p_tree->key_value )
    {
        p_tree->p_left = remove ( p_tree->p_left, key );
    }
    else
    {
        p_tree->p_right = remove ( p_tree->p_right, key );
    }
    return p_tree;
}
```

But there's trouble in paradise in one of the base cases--what exactly do you need to do when you actually find value being removed? Remember that a binary tree needs to maintain the following condition:

- Every value in the tree to the left of the current node must be less than its key value; every value in the tree to the right of the current node must be greater than its key value.

