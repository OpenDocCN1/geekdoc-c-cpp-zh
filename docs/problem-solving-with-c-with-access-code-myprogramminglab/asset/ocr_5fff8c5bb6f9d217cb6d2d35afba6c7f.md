```
```cpp
void insert(NodePtr after_me, int the_number);
//Precondition: after_me points to a node in a linked list.
//Postcondition: A new node containing the_number
//has been added after the node pointed to by after_me.
```
```

A new node is set up the same way it was in the function head_insert in Display 13.4. The difference between this function and that one is that we now wish to insert the node not at the head of the list, but after the node pointed to by after_me. The way to do the insertion is shown in Display 13.8 and is expressed as follows in C++ code:

```
```cpp
//add a link from the new node to the list:
temp_ptr->link = after_me->link;
//add a link from the list to the new node:
after_me->link = temp_ptr;
```
```

The order of these two assignment statements is critical. In the first assignment we want the pointer value after_me->link before it is changed. The complete function is given in Display 13.9.

# DISPLAY 13.9 Function to Add a Node in the Middle of a Linked List

# Function Declaration

```
```cpp
1 struct Node
2 {
3 int data;
4 Node *link;
5 };
6
7 typedef Node* NodePtr;
8
9 void insert(NodePtr after_me, int the_number);
10 //Precondition: after_me points to a node in a linked
11 //list.
12 //Postcondition: A new node containing the_number
13 //has been added after the node pointed to by after_me.
```
```

# Function Definition

```
```cpp
1 void insert(NodePtr after_me, int the_number)
2 {
3 NodePtr temp_ptr;
4 temp_ptr = new Node;
5
6 temp_ptr->data = the_number;
7
8 temp_ptr->link = after_me->link;
9 after_me->link = temp_ptr;
10 }
```
```