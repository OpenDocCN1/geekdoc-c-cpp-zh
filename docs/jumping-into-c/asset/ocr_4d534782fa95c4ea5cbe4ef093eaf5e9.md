# linkedlist.h

```
```cpp
struct Node
{
    Node *p_next;
    int value;
};

Node* addNode (Node* p_list, int value);
void printlist (const Node* p_list);
```
```

# Sample Code 53: linkedlist.h

# linkedlist.cpp

```
```cpp
#include <iostream>
#include "linkedlist.h"

using namespace std;

Node* addNode (Node* p_list, int value)
{
    Node *p_new_node = new Node;
    p_new_node->value = value;
    p_new_node->p_next = p_list;

    return p_new_node;
}

void printlist (const Node* p_list)
{
    const Node* p_cur_node = p_list;
    while ( p_cur_node != NULL )
    {
        cout << p_cur_node->value << endl;
        p_cur_node = p_cur_node->p_next;
    }
}
```
```

# Sample Code 54: linkedlist.cpp

# orig.cpp

```
```cpp
#include <iostream>
#include "linkedlist.h"

using namespace std;

int main ()
{
    Node *p_list = NULL;
    for ( int i = 0; i < 10; ++i )
    {
        int value;
        cout << "Enter value for list node: ";
        cin >> value;
        p_list = addNode( p_list, value );
    }

    printList( p_list );
}
```
```