strate that our List can store data of any type—normally a data structure’s elements are all of the same type. Next stores a reference to the next ListNode object in the linked list. The ListNode constructors (lines 18 and 22–26) enable us to initialize a ListNode that will be placed at the end of a List or before a specific ListNode in a List, respectively. ListNode is not a public class, because only class List needs to manipulate ListNodes.

# Class List

Class List (lines 30–161) contains private instance variables firstNode and lastNode—references to the first and last ListNodes in a List, respectively. The constructors (lines 37–41 and 44) initialize both references to null and enable us to specify the List’s name for output purposes. InsertAtFront (lines 49–59), InsertAtBack (lines 64–74), RemoveFromFront (lines 77–97) and RemoveFromBack (lines 100–130) are the primary methods of class List. Method IsEmpty (lines 133–136) is a predicate method—such a method checks a condition and returns a bool value without modifying the object on which it’s called. In this case, the method determines whether the list is empty (i.e., firstNode is null). (IsEmpty also could have been implemented as a getter-only property.) If the list is empty, method IsEmpty returns true; otherwise, it returns false. Method Display (lines 139–160) displays the list’s contents. A detailed discussion of class List’s methods follows Fig. 19.5.

# Class EmptyListException

Class EmptyListException (lines 164–176) defines an exception class that we use to indicate illegal operations on an empty List.

# Class ListTest

Class ListTest (Fig. 19.5) uses the linked-list library to create and manipulate a linked list. [Note: In the project containing Fig. 19.5, you must add a reference to the class library containing the classes in Fig. 19.4.] Line 11 creates a new List object and assigns it to variable list. Lines 14–17 create data to add to the list. Lines 20–27 use List insertion methods to insert these values and use List method Display to output the contents of list after each insertion. The values of the simple-type variables are implicitly boxed in lines 20, 22 and 24 where object references are expected. The code inside the try block (lines 32–46) removes objects via List deletion methods, outputs each removed object and outputs list after every deletion. If there’s an attempt to remove an object from an empty list, the catch at lines 48–51 catches the EmptyListException and displays an error message.

```
1 // Fig. 19.5: ListTest.cs
2 // Testing class List.
3 using System;
4 using LinkedListLibrary;
5
6 // class to test List class functionality
7 class ListTest
8 {
9 static void Main()
10 {
11 var list = new List(); // create List container
```

Fig. 19.5 | Testing class List. (Part 1 of 3).