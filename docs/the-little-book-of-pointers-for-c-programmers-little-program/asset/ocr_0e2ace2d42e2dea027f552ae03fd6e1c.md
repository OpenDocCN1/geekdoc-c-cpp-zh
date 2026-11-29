keyboard. A queue ensures that the correct order is maintained so your spreadsheet and word processor work as intended.

# ### Queues as Doubly-linked Lists

In this next example, I’ve adapted my doubly-linked list so that I can use it as a queue. There are other ways of programming queues but this is a convenient way of doing it. As before, LISTITEM defines list elements; LIST is the ‘list manager’ that keeps track of the first and last elements in the queue:

```
typedef struct listitem {
    struct listitem *next;
    struct listitem *prev;
    int data;
} LISTITEM;

typedef struct {
    struct listitem *first;
    struct listitem *last;
} LIST;

LIST list;
```

The two really important new features of this code are the enqueue( ) and dequeue( ) functions. The enqueue( ) function is used to add a new item to the back of the queue; dequeue( ) is used to remove an item from the front of the queue:

```
void enqueue(LISTITEM *item) {
    LISTITEM *temp;
    temp = list.last;
    list.last = item;
    item->prev = temp;
    item->next = (LISTITEM*)0list;
    temp->next = item;
}

LISTITEM *dequeue( ) {
    LISTITEM *temp;
    temp = list.first;
    if (temp == (LISTITEM*)0list) {
        temp = NULL;
    } else {
        list.first = temp->next;
        list.first->prev = (LISTITEM*)0list;
    }
    return temp;
}
```