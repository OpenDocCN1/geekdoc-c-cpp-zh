
Each Student has idNumber, name, and phoneNumber fields, as well as a shaded statement that contains another Student who represents the next Student on the class list. Each Student also has a ToString() method that overrides the Object class version; it constructs and returns a string of student data.

```
public class Student
{
   private int idNumber;
   private string name;
   private string phoneNumber;
   private Student nextStudent;
   public int IdNumber { get; set; }
   public string Name { get; set; }
   public string PhoneNumber { get; set; }
   public Student NextStudent { get; set; }
   public override string ToString()
   {
      return ("Student #" + IdNumber + " " + Name + " " + PhoneNumber);
   }
}
```

### Figure 19-1 A self-referential Student class

Self-referential objects can be linked to make useful structures. For example, Figure 19-2 illustrates the data that might be stored in several Student objects and how the objects are linked to create a list. Each Student in the list in Figure 19-2 contains a reference (called nextStudent) that indicates, or points to, the next Student to notify. The last Student does not have to notify any other Student, so the last Student's nextStudent reference is null.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_877_0.png)

### Figure 19-2 Student objects linked together

Instead of using a list like the one in Figure 19-2, you could store a list of Students in an array. A major disadvantage of using an array is that it has a fixed size. Therefore, if you decide to store Students in an array, you are faced with the following dilemma:

- You can define an array with just enough room to hold the current list, but you will run out of room if more objects must be added.
- You can define the array to be much larger than currently needed, but you waste memory, and if enough new objects are added, you still might run out of room.

When you maintain a sequence of self-referential objects instead of using an array to store them, you run out of room only when the computer's memory is physically exhausted.

Another advantage to using a list is that it is easier to insert new objects than it is with an array. Consider the list of Students in Figure 19-2. If the Students were stored in an array and a new Student with idNumber: 106 joined the class, you would have to handle the new student in one of the following ways:

- If the original array was declared to contain only four Students, a new array would have to be declared and all the existing Students would have to be copied to the new array, adding the new Student in the correct slot.
- If the original array had been made larger in anticipation of possible new Students, there would be enough room for the new Student. (On the other hand, space would be wasted until the new Student joined the class.) The correct location for the new Student would have to be determined based on ID number, the Students in the array after that point would each have to be moved down one element, and the new Student could be inserted into the correct array element.

In either of these scenarios, Student objects would have to be copied. If the objects were large or numerous, or both, the process could be quite time consuming.

On the other hand, if the Student list is maintained using self-referential objects, you need to do only the following when a new Student 106 joins the class:

- Change the Student reference of Student 104 so it points to the new Student 106.
- Make sure the Student reference for the new Student 106 holds the Student who follows logically—Student 108.

Figure 19-3 illustrates the process. When you use the list of self-referential objects, no objects need to be copied from one memory location to another; instead, just two assignments are made to maintain the logical order of the list.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_878_0.png)

### Figure 19-3 Inserting a new object into an existing list

> JAVA TIP If you use the new operator to allocate memory and not enough is available, the operator throws an OutOfMemoryException.

When arrays are stored in memory, each element resides in memory contiguous to the next one. Therefore, when you use a loop to vary a subscript as you traverse an array, access is very fast. When you store objects in a list with self-referential members, access is slower because objects are not stored in adjacent memory locations. You cannot go directly to an object as you can when you use an array; instead you must start with the first object in the list, obtain its reference to the next object, obtain its reference to the next object, and so on. Therefore, it is often more efficient to use an array of objects when you know how many objects you will have, or when the array will always be processed sequentially, but you might prefer to use a list of self-referential objects when you cannot predict the number of objects.

### TWO TRUTHS AND A LIE: UNDERSTANDING SELF-REFERENTIAL CLASSES

- 1. A self-referential class contains a reference to an object of the same type.
- 2. When you maintain a sequence of self-referential objects instead of using an array to store them, you run out of room only when you run out of computer memory.
- 3. When you use an array instead of maintaining a sequence of self-referential objects, it is easier to insert new objects into the list.

## CREATING AND USING LINKED LISTS

A **linked list** is a sequence of objects that are connected by references. Each object in a linked list is a **node**. The data in Figures 19-2 and 19-3 represent a linked list.

When you use a linked list in a program, you typically use the first object, and then you use its link to access the succeeding object. After you use the second object, you use its link to access the next object, and so on. You typically continue to process objects until the link that belongs to the last object is null.

Suppose you have a linked list with just one `Student` in it. That `Student` has an ID number, name, phone number, and a `nextStudent` link that is set to `null`. The method in Figure 19-4 could be used to display the linked list. The method receives a `Student` parameter named `current`. As long as the `current` Student is not null, the `Student` data is displayed. Then the value of `current` is changed to become a reference to the next `Student` on the list. When just one `Student` is listed, the value of `current` becomes `null` after the first `Student` is displayed, and the loop ends.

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

### Figure 19-4 The DisplayList() method

Next, assume there are two Students in a linked list. When the first is passed to the DisplayList() method, the Student’s data is displayed, and current becomes the address pointed to by its nextStudent reference—that is, the address of the second Student. The reference is not null, so the second Student’s data is displayed, and the value of current becomes the second Student’s nextStudent reference, which is null. No matter how many Students are in the linked list, the DisplayList() method correctly displays each one in order.

It is important to understand the technique of setting a variable reference like current to the next object in sequence in a list, because the technique is useful for traversing any list that is connected by references. It works because when you finish processing any current object in a list, the new current object becomes the next one in order.

## CREATING A LINKED LIST

Assume you have data for one Student who is the first Student in a linked list. The single Student has a nextStudent value of null. To add a subsequent Student to the list, you must allocate memory for the new Student and change the first Student’s nextStudent value to become a reference to the newly created Student. **Dynamic memory allocation** is the allotment of new memory during a program’s execution. When you want to insert a new object in a linked list, a new memory location must be assigned for it. You use the new operator to allocate memory.

The basic logic to adding a second student to the existing linked list is as follows:

- 1. Allocate memory for the new `Student`.
- 2. Get the data for the new `Student`.
- 3. Set the first `Student`'s `nextStudent` value to refer to the new `Student`.
- 4. Set the second `Student`'s `nextStudent` value to `null` because the second `Student` is now at the end of the list.

Figure 19-5 shows how a new Student (ID 108) is appended to a linked list that previously contained just one node.

![](img/eb7f478c8faf5839c481ed4df6f56c8b_880_0.png)
