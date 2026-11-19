
![](img/53ef1200f60fbd6d474acc5e9724d107_274_0.png)

```
free (q);
return head;
}
/* not deleting the head node
Node * p = head;
q = p -> next; // p is before q
while ((q != NULL) && ((q -> value) != val))
{
    // check whether q is NULL before checking q -> value
    p = p -> next;
    q = q -> next;
}
if (q != NULL) // q -> value matches val
{
    // delete the node whose value is val
    p -> next = q -> next;
    free (q);
}
return head;
}
```

Lines 20 to 25 find the node whose value is val. The while loop stops in one of two conditions: either q is NULL or q -> value is val. To avoid a memory error, the function must check the first condition before checking the second condition. If q is NULL, then the second condition is not checked. When q is NULL, the first part of the logical AND (&&) expression is false and the entire logical AND expression is false. The program does not check whether q -> value is the same as val. This is called short-circuit evaluation and C programs often rely on it. Lines 23 and 24 move p and q to their next nodes. Since q is initialized to p -> next, the code inside the entire block always keeps q and p -> next point to the same node.

If q is NULL at line 26, no node in the linked list stores val and no node needs to be deleted. If q is not NULL, then a node whose value is val has been found. The function changes p -> next to q -> next. This bypasses the node q that is about to be deleted. In this method, q is the node to be deleted and p is the node before q. It is necessary to keep p because it is not possible to go backward from q to p. The function then frees the memory pointed to by q. Using q's value after free(q) will cause segmentation fault. Please be aware that

```
free(q);
```

does not set q's value to NULL. Thus, q's value is still a memory address (not NULL) but this piece of memory is no longer valid after free.

## 19.6 Print a Linked List

List_print is more straightforward than the previous functions because it does not need to change the list. The function goes through the nodes one-by-one and prints the values.

```
// CH19:listprint.c

#include "list.h"
#include <stdio.h>
void List_print(Node * head)
{
    printf("\nPrint the whole list:\n");
    while (head != NULL)
    {
        printf("%d ", head -> value);
        head = head -> next;
    }
    printf("\n");
}
```

This function is called at line 11 of listmain.c shown in the next section.

```
List_print(head);
```

Please notice that the argument is head, not &head. The List_print function changes head. Will this function lose the list after printing? The answer is No. In this function, head is an argument and it exists in only this function's frame. When this function ends, this head is removed from the stack memory.

## 19.7 Destroy a Linked List

List_destroy destroys the whole list, releasing the memory for each node. The function keeps a pointer p for the node after the node to be deleted.

```
// CH19:list_destroy.c
#include "list.h"
#include <stdlib.h>
void List_destroy(Node * head)
{
    while (head != NULL)
    {
        Node * p = head -> next;
        free (head);
        head = p;
    }
}
```

The following main function shows how to use the linked list functions we have developed in this chapter.

```
// CH19:listmain.c
#include "list.h"
#include <stdlib.h>
#include <stdio.h>
int main(int argc, char * argv[])
{
    Node * head = NULL; /* must initialize it to NULL */
    head = List_insert(head, 917);
    head = List_insert(head, -504);
    head = List_insert(head, 326);
    List_print(head);
    head = List_delete(head, -504);
    List_print(head);
    head = List_insert(head, 138);
    head = List_insert(head, -64);
    head = List_insert(head, 263);
    List_print(head);
    if (List_search(head, 138) != NULL)
    { printf("138 is in the list\n"); }
    else
    { printf("138 is not in the list\n"); }
    if (List_search(head, 987) != NULL)
    { printf("987 is in the list\n"); }
    else
    { printf("987 is not in the list\n"); }
    head = List_delete(head, 263); // delete the first Node
    List_print(head);
}
```

```
head = List_delete(head, 917); // delete the last Node
List_print(head);
List_destroy(head); // delete all Nodes
return EXIT_SUCCESS;
}
```

This is the Makefile

```
# CH18:Makefile
GCC = gcc
CFLAGS = -g -Wall -Wshadow
VALGRIND = valgrind --tool=memcheck --verbose --log-file=valog
SRCS = listdelete.c listinsert.c listprint.c
SRCS += listdelete.c listmain.c listsearch.c
OBJS = $(SRCS:%.c=%.o) # OBJS = aredistinct.o main.o

list: $(OBJS)
	$(GCC) $(CFLAGS) $(OBJS) -o $@
	./list
	$(VALGRIND) ./list
	grep "ERROR SUMMARY" valog

.c.o:
	$(GCC) $(CFLAGS) -c $*.c

clean:
	/bin/rm -f *.o list valog
```

The output of this program is:

```
insert 917
insert -504
insert 326
Print the whole list:
326 -504 917
delete -504
Print the whole list:
326 917
insert 138
insert -64
insert 263
Print the whole list:
263 -64 138 326 917
138 is in the list
987 is not in the list
delete 263
Print the whole list:
-64 138 326 917
delete 917
Print the whole list:
-64 138 326
```

## Chapter 20

### Programming Problems Using Linked List

### 20.1 Queues

The function List_insert in Section 19.3 always inserts the new value at the beginning of the list. If we always delete nodes from the front of the list, then the linked list is a stack. In this problem, we change the insert function so that (1) the first inserted value is at the beginning of the list and (2) the value inserted most recently is at the end of the list. If we still remove elements from the beginning of the list we have created a queue, like a line at a store waiting for service.

```c
// CH20: insert_queue.c
Node * List_insert(Node * head, int val)
{
    if (head == NULL)
    {   return Node_construct(val);   }
    Node * p = head -> next;
    // find the last node
    while ((p -> next) != NULL) // not (p != NULL)
    {   p = p -> next;   }
    p -> next = Node_construct(val);
    return head;
}
```

When the if condition is true, (i.e., head is NULL), the list is empty. The inserted node is the first and only node. If head is not empty, the function finds the last node. The last node's next is NULL. Lines 8-9 moves p to its next until its next is NULL and this is the last node of the list. Then, line 10 adds the newly created node as p -> next. There are some common mistakes. First, a function using a linked list should _always_ check whether the list is empty (line 4) before doing anything else. Second, line 8 should be

```
while ((p -> next) != NULL)
```

The purpose is to find the last node in the list. If p -> next is NULL, there is nothing after p and thus p is the last node. It should not be

```
while (p != NULL)
```

In this case, p is NULL after leaving while. As a result, p -> next does not exist and line 10 will cause a segmentation fault.

The third common mistake is line 11. It should be

```
return head;
```

If it is

```
return p;
```

Then only the last two nodes are kept. All the other nodes are lost and this causes memory leak.

### 20.2 Sort Numbers

This problem modifies List_insert so that the values in the list are sorted in ascending order. The function checks whether the list is empty (line 5). If it is empty, the newly created node is returned as the only node. Then, the function checks whether the newly created node’s value is smaller than the value of the first node (line 7). If val is smaller, the newly created node will become the first node. The original first node becomes the second node (line 9). If the program reaches line 12, the newly created node is not the first node of the list. The function finds the location to insert this newly created node. The function finds a node whose value is equal to or greater than val. This node is r in the function. The node before r is q. Thus, the newly created node is between q and r. Two conditions make the program leave while in line 15: (1) when r is NULL and (2) when (r -> value) is no longer smaller than val. Condition (1) means ptr is the last node of the list. Condition (2) means ptr is between q and r. Lines 21 and 22 can handle both cases. Since the list’s first node is unchanged, the function returns head.

```
// CH20:insertsort.c

// List_insert(Node * head, int val)
{
    Node * ptr = Node_construct(val);
    if (head == NULL)
    {
        return ptr; }
    if ((head -> value) > val) // new node becomes the head
    {
        ptr -> next = head;
        return ptr;
    }
    // new node is not the head
    Node * q = head;
    Node * r = q -> next; // q is always before r
    while ((r != NULL) && (r -> value) < val)
    {
        r = r -> next;
        q = q -> next;
    }
    // new node is between q and r; it is OK r is NULL
    q -> next = ptr;
```
