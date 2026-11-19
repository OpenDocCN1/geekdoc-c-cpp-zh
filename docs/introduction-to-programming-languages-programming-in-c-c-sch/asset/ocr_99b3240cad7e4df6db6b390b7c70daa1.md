constructor and linked to the `buffer` pointer in `Q1`, as shown in Figure 3.5. When `Q1` goes out of scope, `Q1` is returned to the stack. Now what happens to the heap object (integer array) linked to `Q1`? If `Q1` is simply deallocated, the object from the heap will hang up and can never be accessed or garbage-collected. To avoid this situation, the C++ runtime system will call the destructor whenever a function exits, to delete any objects that are created in a constructor and are linked to an object that is going out of scope.

In the `foo()` function in the example above, we also created a heap object and linked it to `Q2`. Since this object is not created in a constructor, we must call the `delete` operation outside the destructor to delete the object. We call the delete operation before exiting the `foo()` function. When the object linked to `Q2` is deallocated, what happens to the heap object (integer array) linked to the object, as shown in Figure 3.6? Again, to garbage-collect the heap object created in the constructor, the `delete` operation will call the destructor to delete any objects that are created in a constructor and are linked to an object that is being deleted.

In summary, the destructor will be called in the following situations:

+   1. When a function exits and a local object (from stack) goes out of scope. The destructor will be called to garbage-collect any objects linked to the local object before the memory of the local object goes out of scope.

+   2. When a program (the `main` function) ends and global or static objects exist. Since the `main` function is treated like any other functions, the destructor will be called. However, when the `main` function exits, the entire program exits, the OS will take back the entire memory segment allocated to the program.

+   3. When the `delete` function is called. An object allocated using the `new` operator (from heap) outside the class must be explicitly deallocated using the `delete` operator. The destructor will be called to garbage-collect any objects linked to the object to be deleted.

+   4. When the destructor is explicitly called. The destructor is simply a function. A user can call the destructor function like calling any other functions.

Furthermore, to garbage-collect the memory in a collection of objects, we need to delete each object through an iteration structure. For example, to delete a linked list of object, one cannot simply set the head pointer to null or delete the head only. Below is an example of deleting a linked list using a while loop, which delete the objects one by one from the head to the tail.

```
temp = head;
while (temp != null) {
    temp = temp->next;
    delete head;
    head = temp;
}
```

One can also use a recursive procedure to delete the objects backward from the tail to the head, as shown in the code below:

```
void deleteList(ListNode *p) {
    if (p == null)
        return;
    else {
        deleteList(p->next); // size-(n-1) problem
        delete p;
    }
}
```