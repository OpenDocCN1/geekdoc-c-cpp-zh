

```
void deleteNode(const elemType& deleteItem);
//Function to delete deleteItem from the binary search tree.
//Postcondition: If a node with the same info as deleteItem
//    is found, it is deleted from the binary
//    search tree.
//    If the binary tree is empty or deleteItem
//    is not in the binary tree, an appropriate
//    message is printed.
```

```
private:
void deleteFromTree(nodeType<elemType>* &p);
//Function to delete the node to which p points is
//deleted from the binary search tree.
//Postcondition: The node to which p points is deleted
//    from the binary search tree.
};
```

We leave it as an exercise for you to draw the UML class diagram of the class bSearchTreeType and the inheritance hierarchy. See Exercise 34 at the end of this chapter.

Next, we describe each of these operations.

## SEARCH

The function search searches the binary search tree for a given item. If the item is found in the binary search tree, it returns true; otherwise, it returns false. Because the pointer root points to the root node of the binary search tree, we must begin our search at the root node. Furthermore, because root must always point to the root node, we need a pointer—say, current—to traverse the binary search tree. The pointer current is initialized to root.

If the binary search tree is nonempty, we first compare the search item with the info in the root node. If they are the same, we stop the search and return true. Otherwise, if the search item is smaller than the info in the node, we follow lLink to go to the left subtree; otherwise, we follow rLink to go to the right subtree. We repeat this process for the next node. If the search item is in the binary search tree, our search ends at the node containing the search item; otherwise, the search ends at an empty subtree. Thus, the general algorithm is:

```
if root is nullptr
    Cannot search an empty tree, returns false.
else
    {
    current = root;
    while (current is not nullptr and not found)
        if (current->info is the same as the search item)
            set found to true;
        else
            if (current->info is greater than the search item)
                follow the lLink of current
            else
                follow the rLink of current
    }
```

This pseudocode algorithm translates into the following C++ function:

```cpp
template <class elemType>
bool bSearchTreeType<elemType>::search
        (const elemType& searchItem) const
{
    nodeType<elemType> *current;
    bool found = false;

    if (root == nullptr)
        cout << "Cannot search an empty tree." << endl;
    else
    {
        current = root;

        while (current != nullptr && !found)
        {
            if (current->info == searchItem)
                found = true;
            else if (current->info > searchItem)
                current = current->lLink;
            else
                current = current->rLink;
        }//end while
    }//end else

    return found;
}//end search
```

## INSERT

After inserting an item in a binary search tree, the resulting binary tree must be a binary search tree. To insert a new item, first we search the binary search tree and find the place where the new item is to be inserted. The search algorithm is similar to the search algorithm of the function search. Here, we traverse the binary search tree with two pointers—a pointer, say, current, to check the current node and a pointer, say, trailCurrent, pointing to the parent of current. Because duplicate items are not allowed, our search must end at an empty subtree. We can then use the pointer trailCurrent to insert the new item at the proper place. The item to be inserted, insertItem, is passed as a parameter to the function insert. The general algorithm is:

- a. Create a new node and copy insertItem into the new node. Also set lLink and rLink of the new node to nullptr.
- b. if the root is nullptr, the tree is empty, so make root point to the new node. {
   current = root;
   while (current is not nullptr) //search the binary tree
   {
   trailCurrent = current;
   if (current->info is the same as the insertItem)
   Error: Cannot insert duplicate
   exit
   else
   if (current->info > insertItem)
   Follow lLink of current
   else
   Follow rLink of current
   }
   //insert the new node in the binary tree
   if (trailCurrent->info > insertItem)
   make the new node the left child of trailCurrent
   else
   make the new node the right child of trailCurrent
   }

This pseudocode algorithm translates into the following C++ function:

```cpp
template <class elemType>
void bSearchTreeType<elemType>::insert
   (const elemType& insertItem)
{
   nodeType<elemType> *current; //pointer to traverse the tree
   nodeType<elemType> *trailCurrent; //pointer behind current
   nodeType<elemType> *newNode; //pointer to create the node

   newNode = new nodeType<elemType>;
   newNode->info = insertItem;
   newNode->lLink = nullptr;
   newNode->rLink = nullptr;

   if (root == nullptr)
      root = newNode;
   else
   {
      current = root;

      while (current != nullptr)
      {
         trailCurrent = current;

         if (current->info == insertItem)
         {
            cout << "The item to be inserted is already ";
            cout << "in the tree -- duplicates are not ";
            cout << "allowed." << endl;
            return;
         }
         else if (current->info > insertItem)
            current = current->lLink;
         else
            current = current->rLink;
      } //end while
   }

   if (trailCurrent->info > insertItem)
       trailCurrent->lLink = newNode;
   else
       trailCurrent->rLink = newNode;
}//end insert
```

## DELETE

As before, first we search the binary search tree to find the node to be deleted. To help you better understand the delete operation, before describing the function to delete an item from the binary search tree, let us consider the binary search tree in Figure 19-9.

![](img/aa84ba351d82a9d82a66bc1df372151c_1423_0.png)

FIGURE 19-9 Binary search tree before deleting a node

After deleting the desired item (if it exists in the binary search tree), the resulting tree must be a binary search tree. The delete operation has four cases, as follows:

- Case 1: The node to be deleted has no left and right subtrees; that is, the node to be deleted is a leaf. For example, the node with info 45 is a leaf
- Case 2: The node to be deleted has no left subtree; that is, the left subtree is empty, but it has a nonempty right subtree. For example, the left subtree of node with info 40 is empty, and its right subtree is nonempty.
- Case 3: The node to be deleted has no right subtree; that is, the right subtree is empty, but it has a nonempty left subtree. For example, the left subtree of node with info 80 is empty, and its right subtree is nonempty.
- Case 4: The node to be deleted has nonempty left and right subtrees. For example, the left and the right subtrees of node with info 50 are nonempty.

Figure 19-10 illustrates these four cases.

![](img/aa84ba351d82a9d82a66bc1df372151c_1424_0.png)

FIGURE 19-10 Binary trees of Figure 19-9 after deleting various items

### Case 1:

Suppose that we want to delete 45 from the binary search tree in Figure 19-9. We search the binary tree and arrive at the node containing 45. Because this node is a leaf and is the left child of its parent, we can simply set the lLink of the parent node to nullptr and deallocate the memory occupied by this node. After deleting this node, Figure 19-10(a) shows the resulting binary search tree.

### Case 2:

Suppose that we want to delete 30 from the binary search tree in Figure 19-9. In this case, the node to be deleted has no left subtree. Because 30 is the left child of its parent node, we make the lLink of the parent node point to the right child of 30 and then deallocate the memory occupied by 30. Figure 19-10(b) shows the resulting binary tree.

### Case 3:

Suppose that we want to delete 80 from the binary search tree of Figure 19-9. The node containing 80 has no right child and is the right child of its parent. Thus, we make the rLink of the parent of 80—that is, 70—point to the left child of 80. Figure 19-10(c) shows the resulting binary tree.

### Case 4:

Suppose that we want to delete 50 from the binary search tree in Figure 19-9. The node with info 50 has a nonempty left subtree and a nonempty right subtree. Here, we first reduce this case to either case 2 or case 3 as follows. To be specific, suppose that we reduce it to case 3—that is, the node to be deleted has no right subtree. For this case, we find the immediate predecessor of 50 in this binary tree, which is 48. This is done by first going to the left child of 50 and then locating the rightmost node of the left subtree of 50. To do so, we follow the rLink of the nodes. Because the binary search tree is finite, we eventually arrive at a node that has no right subtree. Next, we swap the info in the node to be deleted with the info of its immediate predecessor. In this case, we swap 48 with 50. This reduces to the case wherein the node to be deleted has no right subtree. We now apply case 3 to delete the node. (Note: Because we will delete the immediate predecessor from the binary tree, we, in fact, copy only the info of the immediate predecessor into the node to be deleted.) After deleting 50 from the binary search tree in Figure 19-9, the resulting binary tree is as shown in Figure 19-10(d).

In each case, we clearly see that the resulting binary tree is again a binary search tree. From this discussion, it follows that to delete an item from the binary search tree, we must do the following:

- 1. Find the node containing the item (if any) to be deleted.
- 2. Delete the node.

We accomplish the second step by a separate function, which we will call `deleteFromTree`. Given a pointer to the node to be deleted, this function deletes the node by taking into account the previous four cases.

From the preceding examples, it is clear that whenever we delete a node from the binary tree, we adjust one of the pointers of the parent node. Because the adjustment has to be made in the parent node, we must call the function `deleteFromTree` by using an appropriate pointer of the parent node. For example, suppose that the node to be deleted is 35, which is the right child of its parent node. Suppose that `trailCurrent` points to the node containing 30, the parent node of 35. A call to the function `deleteFromTree` is:

```
deleteFromTree(trailCurrent->rLink);
```

