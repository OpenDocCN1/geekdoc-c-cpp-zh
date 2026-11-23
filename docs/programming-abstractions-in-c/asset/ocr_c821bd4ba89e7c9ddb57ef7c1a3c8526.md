# Deletion in a linked-list buffer

To delete a cell in a linked list, all you have to do is remove it from the pointer chain. Let’s assume that the current contents of the buffer are

A B C

which has the following graphical representation:

![](bbox=[0.156, 0.246, 0.683, 0.336])

Deleting the character after the cursor means that you need to eliminate the cell containing the B by changing the link field of that cell containing A so that it points to the next character further on. To find that character, you need to follow the link field from the current cell and continue on to the following link field. The necessary statement is therefore

```
cursor->link = cursor->link->link;
```

Executing this statement leaves the buffer in the following state:

![](bbox=[0.156, 0.496, 0.683, 0.586])

Because the cell containing B is no longer accessible through the linked-list structure, it is good policy to free its storage by calling delete, as shown in the following implementation of deleteCharacter:

```
void EditorBuffer::deleteCharacter() {
    if (cursor->link != NULL) {
        Cell *oldCell = cursor->link;
        cursor->link = cursor->link->link;
        delete oldCell;
    }
}
```