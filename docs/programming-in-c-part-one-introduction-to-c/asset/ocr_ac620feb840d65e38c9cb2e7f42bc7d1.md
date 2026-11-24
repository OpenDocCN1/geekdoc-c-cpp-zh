# Linked Lists

Linked lists are fundamental data structures in C that offer dynamic memory allocation and efficient insertion and deletion operations. They consist of nodes, each containing a data element and a pointer to the next node in the sequence.

# *Singly Linked Lists:*

A singly linked list is the simplest form of a linked list. Each node points to the next node in the sequence, and the last node points to NULL, indicating the end of the list. Let's consider a basic implementation:

```
#include <stdio.h>
#include <stdlib.h>

struct Node {
    int data;
    struct Node* next;
};

void printlist(struct Node* head) {
    while (head != NULL) {
        printf("%d -> ", head->data);
```