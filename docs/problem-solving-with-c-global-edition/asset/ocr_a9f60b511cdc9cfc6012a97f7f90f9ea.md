```
back->link = NULL;
front = back;
//First node created and filled with data.
//New nodes are now added AFTER this first node.

temp_ptr_old = temp_ptr_old->link;
//temp_ptr_old now points to second
//node or NULL If there is no second node.

while (temp_ptr_old != NULL)
{
    temp_ptr_new = new QueueNode;
    temp_ptr_new->data = temp_ptr_old->data;
    temp_ptr_new->link = NULL;
    back->link = temp_ptr_new;
    back = temp_ptr_new;
    temp_ptr_old = temp_ptr_old->link;
}
}
}
```

```
13. Queue::Queue()
{
    char next;
    while ( ! empty() ); //remove calls delete.
    next = remove();
}
```

# PRACTICE PROGRAMS

Practice Programs can generally be solved with a short program that directly applies the programming principles presented in this chapter.

+   1. The following program creates a linked list with three names:

```
#include <iostream>
#include <string>
using namespace std;

struct Node
{
    string name;
    Node *link;
};

typedef Node* NodePtr;

int main()
{
    NodePtr listPtr, tempPtr;
```