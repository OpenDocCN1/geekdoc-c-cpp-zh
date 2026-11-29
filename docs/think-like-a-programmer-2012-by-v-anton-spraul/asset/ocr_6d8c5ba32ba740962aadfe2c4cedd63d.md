# # Linked Lists

Now we're going to try something trickier. The pointer manipulations will be more complicated, but we'll keep everything straight now that we know how to crank out the diagrams.

# ## PROBLEM: TRACKING AN UNKNOWN QUANTITY OF STUDENT RECORDS

In this problem, you will write functions to store and manipulate a collection of student records. A student record contains a student number and a grade, both integers. The following functions are to be implemented:

+   - `addRecord` This function takes a pointer to a collection of student records (a student number and a grade), and it adds a new record with this data to the collection.
+   - `averageRecord` This function takes a pointer to a collection of student records and returns the simple average of student grades in the collection as a double.

The collection can be of any size. The addRecord operation is expected to be called frequently, so it must be implemented efficiently.

A number of approaches would meet the specifications, but we're going to choose a method that helps us practice our pointer-based problem-solving techniques: linked lists. You may have already seen a linked list before, but if not, know that the introduction of linked lists represents a kind of sea change from what we have discussed so far in this text. A good problem-solver could have developed any of the previous solutions given enough time and careful thought. Most programmers, however, wouldn't come up with the linked list concept without help. Once you see it and master the basics, though, other linked structures will come to mind, and then you are off and running. A linked list is truly a dynamic structure. Our string arrays were stored in dynamically allocated memory, but once created, they were static structures, never getting any larger or smaller, just being replaced. A linked list, in contrast, grows piece by piece over time like a daisy chain.

# ### Building a List of Nodes

Let's construct a sample linked list of student records. To make a linked list, you need a structure that contains a pointer to the same struct, in addition to whatever data you want to store in the collection represented by the linked list. For our problem, the struct will contain a student number and grade.

```
struct ListNode {
    int studentNum;
    int grade;
    ListNode * next;
};
typedef ListNode * studentCollection;
```

The name of our struct is listNode. A struct used to create a linked list is always referred to as a node. Presumably the name is an analogy to the