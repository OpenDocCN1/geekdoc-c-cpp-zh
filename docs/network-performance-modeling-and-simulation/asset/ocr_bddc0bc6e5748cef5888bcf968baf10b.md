Below we list the type declaration of the cell buffer for our sample switch. This type is an extension of type CBuf discussed in section 10.4.2.

```
class FifoItem : public CBuf {
    friend class Fifo;
    FifoItem *prev, *next; Fifo *Pool;
    FifoItem (Cell *cl) {
        load (cl); prev = next = NULL; Pool = NULL;
    };
    void free () { Pool->Used--; delete this; };
};
```

The extension consists of three pointers; two of them (prev and next) provide bidirectional list links needed to implement the FIFO queue, and the third (Pool) points to the buffer pool (FIFO queue) to which the buffer is linked. The standard constructor builds a buffer from the specified cell and initializes the three pointers to NULL. The free method deallocates the memory assigned to the buffer structure and decrements the usage count of the buffer pool.

Class Fifo, mentioned as a “friend” of FifoItem in the above declaration, represents the actual storage associated with a given output port. Its complete structure is as follows:

```
class Fifo {
    FifoItem *Head, *Tail; int MaxSize, Used;
    void discard (FifoItem *f) {
        if (f->prev != NULL) f->prev->next = f->next;
        if (f->next != NULL) f->next->prev = f->prev;
        if (f == Tail) Tail = f->prev;
        if (f == Head) Head = f->next;
        f->free ();
    };
    Fifo (int s) {
        Head = Tail = NULL; MaxSize = s; Used = 0;
    };
    CBuf *head () {
        CBuf *h;
        if (Head) {
            h = Head;
            if ((Head = Head->next) != NULL) Head->prev = NULL;
            return h;
        } else return NULL;
    };
    void add (Cell *cl) {
```