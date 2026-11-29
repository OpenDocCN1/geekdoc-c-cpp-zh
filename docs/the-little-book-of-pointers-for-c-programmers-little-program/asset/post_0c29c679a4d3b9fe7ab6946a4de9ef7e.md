
## 8 - Queues and Stacks

Queues are very common data structures in programming so you need to understand exactly what they are.

### A Queue is First-In, First-Out

A queue is a list in which the first thing you add is also the first thing that you remove. In other words, if I create a list from A to Z. I would build the list by adding A first and Z last. When I want to remove an item from the queue, I take A first, then, B, C, D and so on. This is called First-In, First-Out or FIFO.

Queues are typically used when you want to deal with things in a time-based order. The things that are added to the queue early on have *higher priority* than the things that are added later. That's the way, for example, that your computer handles a printer queue. You add document 1, then document 2, then document 3 to the queue. And the printer prints them in that order. The first thing you added, document 1, is the first thing that gets printed. In that sense, it has a higher priority than things that were added after it.

### Queues are Everywhere!

Queues are very common data structures in programming. Think of the operating system's event queue. This is the queue that keeps track of keyboard or mouse events. A mouse-move or a mouse-click event is put onto the end of the event-queue where it waits until the operating system has time to process it. It has to wait until all the events *before* it in the queue are processed.

When all the events before it have been processed, the mouse event is pulled off the queue and sent to the program. That ensures that mouse events are processed in the correct order so that, for example, if you clicked the left-mouse button to select a cell in a spreadsheet and you then made a series of mouse moves – each of which generates a mouse-move event – those events are processed in the right order. If they weren't – if for example, the mouse-move events were processed *before* the mouse-click – you wouldn't end up selecting cells as you intended.

Similarly if keyboard events were not processed in the order in which keys were pressed you would never be able to write meaningful sentences in a word processor because the characters would appear in a different order than when entered on the keyboard. A queue ensures that the correct order is maintained so your spreadsheet and word processor work as intended.

### Queues as Doubly-linked Lists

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

The two really important new features of this code are the enqueue() and dequeue() functions. The enqueue() function is used to add a new item to the back of the queue; dequeue() is used to remove an item from the front of the queue:

```
void enqueue(LISTITEM *item) {
    LISTITEM *temp;
    temp = list.last;
    list.last = item;
    item->prev = temp;
    item->next = (LISTITEM*)&list;
    temp->next = item;
}

LISTITEM *dequeue() {
    LISTITEM *temp;
    temp = list.first;
    if (temp == (LISTITEM*)&list) {
        temp = NULL;
    } else {
        list.first = temp->next;
        list.first->prev = (LISTITEM*)&list;
    }
    return temp;
}
```

Think of the queue like this.

![](img/5da56a5669fd4a8f8500f652890826b3_106_0.png)

The queue itself is a list of elements – and I keep pointers to the first element and the last element in the list.

![](img/5da56a5669fd4a8f8500f652890826b3_106_1.png)

When I have a new item that I want to add to the list (here that’s *Element 5*), I add it to the end of the queue. That is called enqueuing. This now becomes the last element. When I want to take an item from the list I take the first item. The item at the start of the queue (here that’s *Element 0*). That is called dequeuing.

![](img/5da56a5669fd4a8f8500f652890826b3_106_2.png)

This is a bit like a line of people waiting to go into a cinema. Person 0 is the first to arrive so Person 0 is at the beginning of the line, that is at the beginning of the queue. Person 4 is the last to arrive and so Person 4 goes to the end of the queue. When another person arrives, Person 5, then Person 5 goes to the end of the queue. When the doors are opened and people start to go into the cinema, the person at the beginning of the queue, Person 0, goes first... In programming jargon, Person 0 is dequeued. Meanwhile, another person, Person 6, arrives and is added to the end of the queue. In the jargon, Person 6 is enqueued.

I don't plan to go over the code of this program in the same minute detail as when I explained doubly-linked lists. If you followed that tutorial carefully, you should be able to work out what is going on by loading and running the *Queue* project yourself. Take time to look at the *enqueue()* function. That goes to the end of the list – with the help of the *list.last* pointer:

```
    temp = list.last;
```

It adds a new item (here *item* is a pointer to a LISTITEM) the end of the list:

```
    list.last = item;
```

It assigns the new item's *prev* pointer to *temp* (that is *list.last*) which is the previous element in the queue and its *next* pointer to *list*. The end result is that the new item is put at the back of the queue:

```
    item->prev = temp;
    item->next = (LISTITEM*)&list;
```

And finally I reset the *next* pointer of *temp* to point to the newly added item. At the moment *temp* is pointing to the item that *was* the final item of the queue (*list.last*) *before* I added the new item:

```
    temp->next = item;
```

The *dequeue()* function does exactly the opposite. It gets the element at the front of the queue, using *list.first*, removes it, returns it, and adjusts the pointers so that the new *list.first* pointer to points to the new first item (that is, the one following the item that has just been *dequeued*).

In the *main()* function, the element that was returned by *dequeue()* is tested to ensure that it is a valid struct. Here it will be *NULL* if it *isn't*, because what *dequeue()* will return in that case, that is if there is nothing left in the queue. If the struct is not *NULL* I just print out its data and then free its memory:

```
temp = dequeue();
if (temp != NULL) {
    printf("data is %d\n", temp->data);
    free(temp);
}
```

When I run it you can see the result.

```
first item = 0
last item = 2

data is 0
data is 1
data is 2
```

The queue is created – enqueued - with the struct containing 0 first and the struct containing 2 last. And when it’s dequeued, that order is maintained. The first in, 0, is the first out, then 1, then 2.

### A Stack is Last-In, First Out

A stack is another very important type of data structure. Whereas a queue is a First-In-First-Out structure (where the first thing that’s added to the queue is also the first thing that’s taken off the queue), a stack is a Last-In-First-Out structure. The last thing – that is the thing most recently added to the stack – is the first thing that’s taken off it.

![](img/5da56a5669fd4a8f8500f652890826b3_108_0.png)

### Stack vs queue

**Queue =** *First-In-First-Out* (FIFO). You can think of a queue as a bit like a line of people waiting to go to the cinema. First come, first served. The first to join the queue is also the first to leave the queue.

**Stack =** *Last-In-First-Out* (LIFO). But a stack is like a stack of plates. The last thing to be added in the stack, the plate right at the top, is the first to be taken off the stack (when I’m ready for my dinner).

### Implementing a Stack

While a stack could be implemented as a linked list, that’s not really necessary. In fact, unlike a queue or any type of linked list, a stack is typically declared to be of a fixed size. If you have a fixed size stack and you want to increase its size you would need to allocate a new block of memory and copy the existing stack elements into it. But for the sake of simplicity I’m not going to do that.
