```
public static void DisplayList(Student current)
{
    while(current != null)
    {
        Console.WriteLine(current.ToString());
        current = current.NextStudent;
    }
}
```

Figure 19-4 The DisplayList() method

Next, assume there are two Students in a linked list. When the first is passed to the DisplayList() method, the Student’s data is displayed, and current becomes the address pointed to by its nextStudent reference—that is, the address of the second Student. The reference is not null, so the second Student’s data is displayed, and the value of current becomes the second Student’s nextStudent reference, which is null. No matter how many Students are in the linked list, the DisplayList() method correctly displays each one in order.

It is important to understand the technique of setting a variable reference like current to the next object in sequence in a list, because the technique is useful for traversing any list that is connected by references. It works because when you finish processing any current object in a list, the new current object becomes the next one in order.

# CREATING A LINKED LIST

Assume you have data for one Student who is the first Student in a linked list. The single Student has a nextStudent value of null. To add a subsequent Student to the list, you must allocate memory for the new Student and change the first Student’s nextStudent value to become a reference to the newly created Student. **Dynamic memory allocation** is the allotment of new memory during a program’s execution. When you want to insert a new object in a linked list, a new memory location must be assigned for it. You use the new operator to allocate memory.

The basic logic to adding a second student to the existing linked list is as follows:

+   1. Allocate memory for the new `Student`.
+   2. Get the data for the new `Student`.
+   3. Set the first `Student`'s `nextStudent` value to refer to the new `Student`.
+   4. Set the second `Student`'s `nextStudent` value to `null` because the second `Student` is now at the end of the list.

Figure 19-5 shows how a new Student (ID 108) is appended to a linked list that previously contained just one node.

![](bbox=[0.825, 0.555, 0.965, 0.695])