of counting the items in a list. Here I'll use a queue, which is a doubly-linked list. The function, queue_length() counts the elements in the list and returns an integer.

```c
int queue_length(LIST *queue) {
    LISTITEM *temp;
    int length;

    temp = queue->first;        // get the 'first' item
    length = 0;                // Initialize the length
    do {
        if (temp == (LISTITEM*)queue) {
            temp = NULL;       // break out of do...while loop
            break;
        }
        temp = temp->next;      // get the next item in the queue
        length = length + 1;
    } while (temp != NULL);

    return length;
}
```

The function is called with a parameter named queue which is a pointer to a LIST struct. As in previous programs, LIST is a struct which contains pointers to the first and last elements in a list. I have declared a variable list, the 'header' or 'list manager' whose job it is to keep track of the start and end of the queue:

```c
typedef struct {
    struct listitem *first;
    struct listitem *last;
} LIST;

LIST list;
```

As in my other examples, when the list is empty, the pointers in list point to the list struct itself:

```c
list.first = (LISTITEM*)&list;
list.last = (LISTITEM*)&list;
```

The address of `list` is passed to `queue_length()`:

```c
queue_length(&list)
```

## Pointer parameters

Look at the declaration of the parameter `queue` in the `queue_length()` function:

```c
int queue_length(LIST *queue)
```

Clearly this shows that `queue` is a pointer to `LIST`. And yet my code doesn't pass a *pointer* to the function. It passes an *address*:

```c
queue_length(&list)
```

It turns out that when a parameter is declared as a pointer, its value may be initialized either by passing a pointer or by passing an address. When a *pointer* is passed, the value of the pointer parameter is initialized with the value of the pointer argument. When an *address* is passed, the value of the pointer parameter is initialized with the address.

In `queue_length()` I declare a `temp` variable which is a pointer to `LISTITEM` and I assign to `temp` the *first* pointer in the `LIST` struct (the struct pointed to by `queue`):

```c
temp = queue->first;
```

When the queue is empty, the `list` struct's pointers (remember that `queue` points to the `list` struct) will be pointing to the `list` struct itself. So my code tests to see if `temp` points to `list`. Since `temp` is a pointer to `LISTITEM`, not to `LIST`, I have had to cast `queue` to a pointer to `LISTITEM` when testing this. If `temp` *does* point to `list` then the queue is empty and the function exits:

```c
if (temp == (LISTITEM*)queue) {
    temp = NULL;
    break;
}
```

The `length` variable was initialized to 0 earlier in the function, so if the queue is empty, 0 is the value that's returned. Otherwise, the code keeps moving through the elements in the queue using their next pointers and incrementing the length variable each time:

```c
temp = temp->next;
length = length + 1;
```

When I get to the end of the queue, temp will be pointing to the list struct - I then set temp to NULL and that provides the end condition for the do...while loop:

```c
while (temp != NULL);
```

The function then exits returning the value of the local variable length.

This simple way of iterating over the elements in a queue, or other types of linked list, can be used to do other things too - not just count them. It is a generic technique for iterating through list elements. It might be useful in all kinds of different places when you need to do some operation, or calculation, on all the elements of a list. For example, you may want to calculate a total of the values of a certain field in each struct in the list; or you may want to change the values of certain fields.

If you run the QueueLength program, this is what you will see:

```
At start, the length of the queue is 0
After initialization, the length of the queue is 3

The length of the queue is now 3
Dequeued item. Data is 0
The length of the queue is now 2
Dequeued item. Data is 1
The length of the queue is now 1
Dequeued item. Data is 2
The length of the queue is now 0
```

At the outset the queue is empty so its length is 0. Then I add three structs so its length is now 3. Then I dequeue, removing items one by one from the queue and displaying the new length which, as you would expect is initially 3 then 2, then 1 and finally, when no more items remain, 0.

# Copying a List

Sometimes you may need to make a copy of a list. There are lots of ways of doing that. Some ways may be simpler, some ways may be more elegant, and some ways may be faster than others. Here I am aiming for simplicity and I will continue to use a queue.

![](img/5da56a5669fd4a8f8500f652890826b3_118_0.png)

## Keep It Simple!

Bear in mind that the examples in this chapter are kept deliberately simple. There are many more ways of using lists to create much more complex data structures. This is not a book about data structures and algorithms, however, and my aim is to help you understand how to create and manipulate lists by adding and deleting items, iterating over lists of items and ensuring that list pointers all point to valid items. Once you understand all that, you can refer to books of algorithms in order to see how these techniques can also be used with numerous other data structures.

Since I have already implemented `enqueue()` and `dequeue()` functions I already have much of the work done. To make a copy of an existing list I can transfer the items from one list by dequeueing them and adding those items to another list by enqueueing them. In the *ListTransfer* program, I start by declaring my two queue `LIST` structs: src is the source queue, dst is the destination queue:

```c
LIST src;
LIST dst;
```

In `main()`, I initialize their first and last pointers to point to themselves, which is my way of showing that they start out as empty queues:

```c
src.first = (LISTITEM*)&src;
src.last = (LISTITEM*)&src;
dst.first = (LISTITEM*)&dst;
dst.last = (LISTITEM*)&dst;
```

Then I add some elements to the source queue using `enqueue()` which is the same function as the one I used in previous examples:

```c
for (int i = 0; i < 3; i++) {
    temp = (LISTITEM*)malloc(sizeof(LISTITEM));
    temp->data = i;
    enqueue(&src, temp);
}
```

Now, I run a do...while loop to dequeue the source queue, src. This returns a list element which I assign to temp at each turn through the loop. I build the new queue by passing the dequeued element, temp, to my enqueue() function, calling it with the dst (destination queue) LIST struct:

```c
do {
    temp = dequeue(&src);
    if (temp != NULL) {
        printf("data is %d\n", temp->data);
        enqueue(&dst, temp);
    }
} while (temp != NULL);
```

When I pass dst as an argument to enqueue() I precede the variable name with the address-of & operator: &dst. So I am actually passing, not the struct itself but the address of the dst struct. As explained earlier, when an address is passed as an argument, the value of a matching pointer parameter, such as queue, will be initialized with that address:

```c
void enqueue(LIST *queue, LISTITEM *item)
```

Finally, in these two loops I call dequeue() with the two queues and display the result. This shows me the items in the destination queue (the one into which they were copied). The source queue will be empty now so I don't even try to display its items:

```c
printf("destination queue ....\n");
do {
    temp = dequeue(&dst);
    if (temp != NULL) {
        printf("destination data is %d\n", temp->data);
        free(temp);
    }
} while (temp != NULL);
printf("source queue ....\n");
temp = dequeue(&src);
if (temp == NULL) {
    printf("source queue is empty\n");
}
```

This is what I see:

```
building destination queue ...
data is 0
data is 1
data is 2
destination queue ...
destination data is 0
destination data is 1
destination data is 2
source queue ...
source queue is empty
```

This shows that the elements from the source queue were added to the destination queue and removed from the source queue, leaving the source queue empty at the end.

In this example, whenever I add items to the destination queue I delete them from the source queue. I dequeue the source – removing elements – and then enqueue the destination – adding elements.

If you want to keep the source queue intact so that you end up with two copies, you could simply iterate through the source queue, instead of dequeuing them. I did that in the previous example, QueueLength, where I iterated over items in order to count them.

But be careful if you do that. If you end up with two queues that point to the same elements and one queue deletes an element without informing the other queue that it has done so, you could create big problems for yourself. Because one queue will now contain elements that point to something that no longer exists. I’ll have more to say about this problem when I explain deep and shallow copying in Chapter 10.

# Removing an Element from Within a List

We’ve used stacks and queues to remove items from the start or end of a list. But how would you delete an item from the middle of a list?

Often when you add or delete items to and from a list you do so in strict sequential order. That is, you add or delete the item from one end of the list, then the next item and so on. With a queue, you add items at the end of the queue and take items from the front of the queue. With stacks you add items on the top and take them off the top as well.

But what happens if you want to delete an item from somewhere inside a list or at a specific index in the list? That’s a bit more difficult because you need to deal with any pointers from the elements on either side of the deleted item.

Let’s take an example. Here I have a list (or a small part of a longer list) in which Element 9 and Element 11 both point to Element 10. And Element 10 has pointers to both Element 9 and Element 11. Let’s now suppose that I want to delete Element 10…
