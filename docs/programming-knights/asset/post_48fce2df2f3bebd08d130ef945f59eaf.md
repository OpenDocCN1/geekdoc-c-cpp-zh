
## 17.4 Linked List: Insertion

In order to build a linked list, we must be able to insert items into an existing one. Typically, a list will start as empty and will have values inserted into it. In order for the initial insert to work, it's important that the initial list be set to NULL, since this is how we detect an empty list. Furthermore, it's always important for the last node of a list to be set to NULL explicitly, because that NULL value is what we will use to check to see if we've reached the end of the list.

### Insert To Front

In some linked lists, it doesn't matter which order the items are stored. In these cases, the most efficient procedure for an insert is to the front of the list, since there's no need to iterate to the end of the existing list to insert an item. The amount of time it takes to insert an item into the front of an existing linked list is constant. Namely, it's not dependent on the size of the existing list. No matter how long the existing list is, our code will do the same number of steps.

Our strategy is as follows:

- 1) Create a new node to insert into the list storing the item we would like to insert. malloc will be used to create this new node.
- 2) Store the desired value into this new node.
- 3) Connect this new node to the front of the existing list by changing the next pointer of the new node.
- 4) Since we are writing a function to do this task, and the function won't have the ability to change a pointer from the calling function, we must return the new head of the resulting linked list. The function that calls insert MUST store this return value. (This will be illustrated shortly.)

First, let's view the code for this function:

```
struct node* insert_front(struct node *front, int num) {
    struct node *temp;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));

    // Store the new data in this node.
    temp->data = num;

// Link this new node to the original list.
temp->next = front;

// Return the new head of the list.
return temp;
}
```

Literally, there is a one-to-one correspondence between the list in our strategy and the four substantive lines of code in this function.

Let's trace through one example of this function being called from a main function.

Let's assume that in main we have created a pointer to the front of a linked list called my_list and that my_list is pointing to a list containing three values, 3, 1 and 7, as in our previous example. From this position, consider the following function call from main:

```
my_list = insert_front(my_list, 4);
```

Before the function call, the picture is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_0.png)

Right after the function is called, our picture will look as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_1.png)

After the malloc line, we have:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_477_2.png)

The following two lines of code result in this picture:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_0.png)

At this point, we return temp to main. From there, main reassigns my_list to point to what temp was pointing to during the function. By the time this assignment is made, all the variables from insert_front have disappeared, but the dynamically allocated memory, the node storing 4, remains and our final picture in main looks like this:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_1.png)

Thus, after the function has completed, we have inserted the desired item into the front of the original list. If the original list is empty, note that this function still works because my_list will point to NULL before the function call. Consider the following lines of code in main:

```
struct node* my_list = NULL;
my_list = insert_front(my_list, 7);
```

The picture after running the line of code temp->next = front; in the function is as follows:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_478_2.png)

The key here is that when insert_front is finished, because my_list was originally NULL, now, the next component of the node storing 7 will be NULL. From this example, we can see exactly how multiple calls to this function will build up the list.

### Insert in Order

The mechanics of inserting an item into the front of a linked list have already been discussed. Now, we must utilize this information to create a function that inserts an item into a linked list in order. The key idea is that we need to use a helper pointer (iter) to iterate through our list. In particular, we need that helper pointer to end up at the node BEFORE where we want to insert our new node. Consider the example below, where we are inserting a node storing 7 into the list shown:

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_0.png)

Notice that ultimately, we need to move 5's next pointer to temp. If iter were pointing to 9, we'd have no access to 5's next pointer, so this is exactly where we want iter to point.

From this point, we need to make two changes:

- (1) Make temp's next point to 9 (this is iter->next)
- (2) Make iter's next point to 7 (this is temp)

The line of code which takes care of (1) is

```
temp->next = iter->next;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_479_1.png)

Now, let's look at the effect of (2):

```
iter->next = temp;
```

![](img/bbbd8c71a6bd5bba7787e429c04163d6_480_0.png)

Now that we've solved this problem, the only issue we have to deal with is how to move iter to the correct location. Since it needs to go "a spot before", we need to actually look at iter->next->data before we choose to move iter. Assuming that our list is NOT NULL, the following code will work:

```
iter = front;
while (iter->next != NULL && iter->next->value < num)
    iter = iter->next;
```

Notice the critical use of short-circuiting here. In particular, if iter->next is NULL, we NEVER evaluate iter->next->value. If the value we are inserting is greater than everything in the list, then, iter will simply point to the last value in the list pointed to by front.

Now that we've taken a look at all of these specifics, we can couple these ideas with the previous ideas about inserting an item into the front of a list to come up with a function that inserts an item into a linked list in order. Here is the breakdown of the tasks of the function:

- (1) Create a new node to store the item to insert.
- (2) Take care of the case of inserting into an empty list. (Here we have to return a pointer to the new front of the list.)
- (3) Take care of the case of inserting an item as the first in the list. (We also have to return a pointer to the new front of the list in this case.)

If we have gotten past this point, we know we must insert our new item somewhere in the middle (or end) of the list. Here are those steps:

- (4) Move our iter pointer to the node before the one we must make the insertion.
- (5) Patch the node to insert to the list.
- (6) Patch the iter pointer to the node to insert.
- (7) Return the original front of the list.

```
struct node* insert_inorder(struct node *front, int num) {
    struct node *temp;
    struct node *iter;

    // Create the new node.
    temp = (struct node*)malloc(sizeof(struct node));
    temp->data = num;
    temp->next = NULL;

    // Take care of case inserting into an empty list.
    if (front == NULL)
        return temp;

    if (num < front->value) {
        temp->next = front;
        return temp;
    }

    // Start iter at the front of the linked list.
    iter = front;

    // Use front to iterate to the right spot to insert temp.
    while (iter->next != NULL && iter->next->value < num)
        iter = iter->next;

    // Patch temp to rest of the list.
    temp->next = iter->next;

    // Patch temp fully into the list by linking to it.
    iter->next = temp;

    // Return a pointer to the front of the list.
    return front;
}
```

## 17.5 Linked List: Deletion

In the beginning section of this chapter, we learned that each malloc should come with a corresponding free. Thus, eventually, once one is done using a linked list, the memory for each node in the list should be freed. Furthermore, during the life of a linked list, it is entirely reasonable to want to delete some of the nodes from the list. Imagine storing a phone book in a linked list. As time goes on, some new friends'
