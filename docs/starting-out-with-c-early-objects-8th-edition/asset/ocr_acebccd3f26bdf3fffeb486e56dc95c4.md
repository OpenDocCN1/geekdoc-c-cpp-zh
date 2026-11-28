# Program 18-4 (continued)

```
9 {
10     stack< int, vector<int> > iStack;
11
12     for (int x = 2; x < 8; x += 2)
13     {
14         cout << "Pushing " << x << endl;
15         iStack.push(x);
16     }
17
18     cout << "The size of the stack is ";
19     cout << iStack.size() << endl;
20
21     // Print items and pop until the stack is empty
22     while (!iStack.empty())
23     {
24         cout << "Popping " << iStack.top() << endl;
25         iStack.pop();
26     }
27     return 0;
28 }
```

# Program Output

Pushing 2
Pushing 4
Pushing 6
The size of the stack is 3
Popping 6
Popping 4
Popping 2

# Checkpoint

+   18.1 Describe what LIFO means.
+   18.2 What is the difference between static and dynamic stacks? What advantages do dynamic stacks have over static stacks?
+   18.3 What are the two primary stack operations? Describe them both.
+   18.4 What STL types does the STL stack container adapt?

# 18.4 Introduction to the Queue ADT

CONCEPT: A queue is a data structure that stores and retrieves items in a first-in-first-out manner.

# Definition

Like a stack, a queue (pronounced “cue”) is a data structure that holds a sequence of elements. A queue, however, provides access to its elements in first-in, first-out (FIFO)