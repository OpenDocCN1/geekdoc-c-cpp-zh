# Program 17-2 (continued)

```
35  {
36      cout << number << " ";
37      // Create a node to hold this number
38      numberList = new ListNode(number, numberList);
39  }
40  // Traverse the list while printing
41  cout << endl << "The contents of the list are: " << endl;
42  ListNode *ptr = numberList;
43  while (ptr != NULL)
44  {
45      cout << ptr->value << " "; // Process node
46      ptr = ptr->next;    // Move to next node
47  }
48  return 0;
49 }
```

# Program Output

```
The contents of the file are:
10  20  30  40
The contents of the list are:
40  30  20  10
```

# Checkpoint

+   17.1 Describe the two parts of a node.
+   17.2 What is a list head?
+   17.3 What signifies the end of a linked list?
+   17.4 What is a self-referential data structure?

# 17.2 Linked List Operations

**CONCEPT:** The basic linked list operations are adding an element to a list, removing an element from the list, traversing the list, and destroying the list.

In this section we develop some simple list classes. The first of these, which we call NumberList, will store values of type double. It is based on the ListNode structure defined in the preceding section and is shown here.

# Contents of NumberList.h

```
1 #include <iostream>
2 using namespace std;
3 class NumberList
4 {
5 protected:
6     // Declare a class for the list node
7     struct ListNode
```