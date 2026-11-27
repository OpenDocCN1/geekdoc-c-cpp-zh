
returns NULL if the list passed to it is empty.

## 13. Write a function ListNode* ListConcat(ListNode* list1, ListNode* list2)

That concatenates the items in list2 to the end of list1 and returns the resulting list.

## Predict the Output

For each of the following program fragments, predict what the output will be.

```
14. ListNode* p = new ListNode(35.4);
p->next = new ListNode(12.6);
p->next->next = new ListNode(4.4);
p->next->next->next = NULL;
ListNode* q = p;
while (q != NULL) {
cout << q->value << " ";
q = q->next;
}
cout << endl;
```

```
15. ListNode* p = new ListNode(35.4);
p->next = new ListNode(12.6);
p->next->next = new ListNode(4.4);
p->next->next->next = NULL;
ListNode* q = p;
while (q != NULL) {
cout << q->value << " ";
q = q->next;
}
cout << endl;
```

```
16. ListNode* p = new ListNode(35.4, new ListNode(12.5));
ListNode* q = p;
while (q != NULL) {
cout << q->value << " ";
q = q->next;
}
cout << q->value;
```

## Find the Errors

17. Assume that the following member functions for performing an operation on a linked list of type NumberList has at least one error. Explain what is wrong and how to fix it.

### A)

```
NumberList::position() {
while(head) {
cout << head->value;
head = head->next;
}
}
```

### B)

```
NumberList::position() {
while(p != head) {
while(p->next) {
cout << p->value;
p = p->next;
}
}
```

### C)

```
NumberNode* previous() {
    ListNode* p = head;
    while (p != NULL) {
        if (p->next == previous)
            return p;
    }
}
```

### D)

```
NumberNode* NumberList() {
    ListNode* nodeHead, *nodeTail;
    nodeHead = head;
    while (nodeHead != NULL) {
        nodeTail = nodeHead->next;
        nodeHead->next = previous;
        previous = nodeHead;
        nodeHead = nodeTail;
    }
    head = previous;
}
```

## Soft Skills

You are the leader of a programming team. You want the programmers on your team to attend a two-day workshop on linked lists, stacks and queues. One of the more junior programmers has already supplied parts of the data structure making it unnecessary for your programmers to write their own. Write the manager a document that justifies the need for the workshop

## Programming Challenges

- 1. Simple Linked List Class

![](img/c9f24889fd2f47832bbfd58a740f2229_1628_0.png)

Using an appropriate definition of ListNode, design a simple linked list class with only two member functions and a default constructor:
void appendNode(double num);
void displayList();

The add function adds a new node containing x to the front (head) of the list, where the list is maintained with the head pointer. The list contains a node with the value x. Test your linked list class by adding various numbers to the list and then testing for membership.

## 2. List Copy Constructor

Modify your list class of Programming Challenge 1 to add a copy constructor. Test your class by adding a copy of a list and then testing membership on the copy.

## 3. List Print

Modify the list class you created in the previous programming challenges to add a print member function. Test the class by starting with an empty list, adding some elements, and then printing the resulting list out.

## 4. Recursive Member Check

Modify the list class you created in the previous programming challenges to use a recursive member function to check for list membership. Test your class.

## 5. List Member Deletion

Modify the list class you created in the previous programming challenges by adding a function to remove an item from the list, and by adding a destructor:

```
void remove(double x);
```

Test the class by adding a sequence of numbers that mixes operations for adding items, removing items, and printing the list.

## 6. List Reverse

Modify the list class you created in the previous programming challenges by adding a member function for reversing the list:

```
void reverse();
```

The member function rearranges the nodes in the list so that their order is reversed. You should do this without creating or destroying nodes.

## 7. List Search

Modify the list class of Programming Challenge 1 (or later) to include a member function

```
int search(Node* a)
```

that returns the position of a number x on the list. The first node in the list is at position 0, the second node is at position 1, and so on. If x does not appear on the list, the search function should return -1. Test the member function using an appropriate driver program.

## 8. Member Insertion By Position

Modify the list class you created in the previous programming challenges by adding a member function for inserting a new item at a specified position:

```
void insert(double x, int pos);
```

![](img/c9f24889fd2f47832bbfd58a740f2229_1630_0.png)

### Solving the Member Insertion By Position Problem

A value of 0 means that x will become the first item on the list, a position of 1 means that x will become the second item on the list, and so on. If x is greater than the length of the list or less than 0, then x is placed at the end of the list.

## 9. Member Removal by Position

Modify the list class you created in the previous programming challenges by adding a member function for deleting a node at a specified position:

```
void remove(int pos);
```

A value of 0 for the position means that the first node on the list (the current head) is deleted. The function does nothing if the value passed for pos is greater or equal to the length of the list.

## 10. List Sort

Modify the List class you created in the previous programming challenge by adding a member function that will sort the list into ascending order by the numeric value of the item stored in the node.

```
void sort();
```

You should sort the list by moving pointers rather than by copying or swapping the contents of the nodes.

## 11. List Template

Program 17.10 destroys linked lists in two different functions: in the destructor for the IntList class and again in the destroyList member function. Improve the program by eliminating this duplication of code.

## 12. Running Back

Program 17.11 makes a person run across the screen, starting near the left edge of the screen and ending near the right edge. Modify the program so that the person turns around and runs back to the starting point.

## CHAPTER 18 Stacks and Queues

## TOPICS

- 18.1 Introduction to the Stack ADT
- 18.2 Dynamic Stacks
- 18.3 The STL stack Container
- 18.4 Introduction to the Queue ADT
- 18.5 Dynamic Queues
- 18.6 The STL queue and priority Containers
- 18.7 Focus on Problem Solving and Program Design: Eliminating Recursion
- 18.8 Focus on Problem Solving and Connecting Postfix Expressions to Infix

## 18.1 Introduction to the Stack ADT

CONCEPT: A stack is a data structure that stores and retrieves items in a last-in-first-out manner.

### Definition

Like an array or a linked list, a stack is a data structure that holds a sequence of elements. Unlike arrays and lists, however, you can only access a stack's data in a last-in-first-out (LIFO) manner. This means that the last item inserted into the stack is the last element removed from the stack. The last element inserted into the stack is the first one removed from the stack (hence the last element inserted is the last one removed).

When visualizing the way a stack works, think of a stack of plates at the beginning of a cafeteria line. When a cafeteria worker puts a clean plate on top of the stack, the last one he or she puts on the stack is the last one taken off. This is illustrated in Figure 18-1.

Figure 18-1

### Applications of Stacks

Stacks are useful data structures for situations that must deal with the first data element of a series. For example, computer systems use stacks while executing programs. There is a stack, called a call stack, where the program returns after completing a task. They also create local variables on a stack. When the function terminates, the local variables are removed from the stack. Some calculators also use a stack to perform mathematical operations. Also, some calculators use a stack for performing mathematical operations.

### Static and Dynamic Stacks

There are two types of stack data structures: static and dynamic. Static stacks have a fixed size and are implemented as arrays. Dynamic stacks are implemented as linked lists and can grow or shrink as needed. In this section you will see examples of both static and dynamic stacks.

### Stack Operations

A stack has two primary operations: push and pop. The push operation causes a value to be stored, or pushed onto the stack. For example, push(20) pushes the value 20 onto the stack. It is capable of holding a maximum of three values. With that stack we execute the following push operations.

```
push(10);
push(20);
push(30);
```
