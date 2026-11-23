# DISPLAY 13.23 Implementation of the Queue Class (part 3 of 3)

```
if (front == NULL) //if you removed the last node
    back = NULL;

delete discard;

return result;
}
} //queue.swap
```

# SELF-TEST EXERCISES

+   12. Give the definition of the copy constructor for the class Queue described in Display 13.21.
+   
+   13. Give the definition of the destructor for the class Queue described in Display 13.21.

# CHAPTER SUMMARY

+   A node is a struct or class object that has one or more member variables that are pointer variables. These nodes can be connected by their member pointer variables to produce data structures that can grow and shrink in size while your program is running.
+   
+   A linked list is a list of nodes in which each node contains a pointer to the next node in the list.
+   
+   The end of a linked list (or other linked data structure) is indicated by setting the pointer member variable equal to NULL.
+   
+   A stack is a first-in/last-out data structure. A stack can be implemented using a linked list.
+   
+   A queue is a first-in/first-out data structure. A queue can be implemented using a linked list.

# Answers to Self-Test Exercises

+   1. Sally
+   Sally
+   18
+   18