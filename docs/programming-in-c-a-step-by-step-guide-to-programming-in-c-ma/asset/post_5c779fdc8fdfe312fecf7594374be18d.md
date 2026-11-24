
- 4. The drawback of implementing a stack using an array is:
  - (a) Stack cannot grow
  - (b) Stack can grow
  - (c) Array cannot grow even if stack is empty
  - (d) Array can grow infinitely

- 5. Postfix expression is used for Evaluation of Expressions. (True/False)

## 14.5 Queue as an Abstract Data Type

A queue is also a list of elements with insertions permitted at one end – called the rear, and deletions permitted from the other end – called the front. This means that the removal of elements from a queue is possible in the same order in which the insertion of elements is made into the queue. Thus, a queue data structure exhibits the FIFO (first in first out) property. Insert and delete are the operations that are provided for insertion of elements into the queue and the removal of elements from the queue, respectively. Shown in Figure 14.3 are the effects of insert and delete operations on the queue. Initially both front and rear are initialized to -1.

![](img/c7b2cbb2f955507c006f5e692cf7124e_349_0.png)

Figure 14.3: Queue operation

### 14.5.1 Array Implementation of a Queue

When an array is used to implement a queue, then the insert and delete operations are realized using the operations available on an array. The limitation of an array implementation is that the queue cannot grow and shrink dynamically as per the requirement.

### Program 14.5: A complete C program to implement a queue by using an array is shown here

```c
#include <stdio.h>
#define MAX 10 /* The maximum size of the queue */
#include <stdlib.h>

void insert(int queue[], int *rear, int value)
{
    if (*rear < MAX - 1)
    {
        *rear = *rear + 1;
        queue[*rear] = value;
    }
    else
    {
        printf("The queue is full can not insert a value\n");
        exit(0);
    }
}

void delete(int queue[], int *front, int rear, int *value)
{
    if (*front == rear)
    {
        printf("The queue is empty can not delete a value\n");
        exit(0);
    }
    *front = *front + 1;
    *value = queue[*front];
}

void main()
{
    int queue[MAX];
    int front, rear;
    int n, value;
    front = rear = -1;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(queue, &rear, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(queue, &front, rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

### 14.5.2 Implementation of a Queue using Linked List Representation

Initially, the list is empty, so both the front and rear pointers are NULL. The insert function creates a new node, puts the new data value in it, appends it to an existing list, and makes the rear pointer point to it. A delete function checks whether the queue is empty, and if not, retrieves the data value of the node pointed to by the front, advances the front, and frees the storage of the node whose data value has been retrieved.

If the above strategy is used for creating a queue with four data values – 10, 20, 30, and 40, the queue gets created as shown in Figure 14.4.

![](img/c7b2cbb2f955507c006f5e692cf7124e_353_0.png)

Figure 14.4: Linked queue

### Program 14.6: A complete C program for implementation of a queue using the linked list is shown here

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    struct node *link;
};

void insert(struct node **front, struct node **rear, int value)
{
    struct node *temp;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node using data value passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->link = NULL;
    if (*rear == NULL)
    {
        *rear = temp;
        *front = *rear;
    }
    else
    {
        (*rear)->link = temp;
        *rear = temp;
    }
}

void delete(struct node **front, struct node **rear, int *value)
{
    struct node *temp;
    if ((*front == *rear) && (*rear == NULL))
    {
        printf("The queue is empty cannot delete Error\n");
        exit(0);
    }
    *value = (*front)->data;
    temp = *front;
    *front = (*front)->link;
    if (*rear == temp)
        *rear = (*rear)->link;
    free(temp);
}

void main()
{
    struct node *front = NULL, *rear = NULL;
    int n, value;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(&front, &rear, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(&front, &rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

### 14.5.3 Circular Queues

The problem with the previous implementation is that the insert function gives a queue-full signal even if a considerable portion is free. This happens because the queue has a tendency to move to the right unless the ‘front’ catches up with the ‘rear’ and both are reset to 0 again (in the delete procedure). To overcome this problem, the elements of the array are required to shift one position left whenever a deletion is made. But this will make the deletion process inefficient. Therefore, an efficient way of overcoming this problem is to consider the array to be circular, as shown in Figure 14.5. Initially both front and rear are initialized to 0.

![](img/c7b2cbb2f955507c006f5e692cf7124e_357_0.png)

Figure 14.5: Circular queues

### Program 14.7: A complete C program for implementation of a circular queue is shown here

```c
#include <stdio.h>
#define MAX 10 /* The maximum size of the queue */
#include <stdlib.h>

void insert(int queue[], int *rear, int front, int value)
{
    *rear = (*rear + 1) % MAX;
    if (*rear == front)
    {
        printf("The queue is full can not insert a value\n");
        exit(0);
    }
    queue[*rear] = value;
}

void delete(int queue[], int *front, int rear, int *value)
{
    if (*front == rear)
    {
        printf("The queue is empty can not delete a value\n");
        exit(0);
    }
    *front = (*front + 1) % MAX;
    *value = queue[*front];
}

void main()
{
    int queue[MAX];
    int front, rear;
    int n, value;
    front = 0;
    rear = 0;
    do
    {
        do
        {
            printf("Enter the element to be inserted\n");
            scanf("%d", &value);
            insert(queue, &rear, front, value);
            printf("Enter 1 to continue\n");
            scanf("%d", &n);
        } while (n == 1);

        printf("Enter 1 to delete an element\n");
        scanf("%d", &n);
        while (n == 1)
        {
            delete(queue, &front, rear, &value);
            printf("The value deleted is %d\n", value);
            printf("Enter 1 to delete an element\n");
            scanf("%d", &n);
        }
        printf("Enter 1 to continue\n");
        scanf("%d", &n);
    } while (n == 1);
}
```

### 14.5.4 Applications of Queues

One application of the queue data structure is in the implementation of priority queues required to be maintained by the scheduler of an operating system. It is a queue in which each element has a priority value and the elements are required to be inserted in the queue in decreasing order of priority. This requires a change in the function that is used for insertion of an element into the queue. No change is required in the delete function.

### Program 14.8: A complete C program implementing a priority queue is shown here

```c
#include <stdio.h>
#include <stdlib.h>
struct node
{
    int data;
    int priority;
    struct node *link;
};
void insert(struct node **front, struct node **rear, int value, int priority)
{
    struct node *temp, *temp1;
    temp = (struct node *)malloc(sizeof(struct node));
    /* creates new node using data value passed as parameter */
    if (temp == NULL)
    {
        printf("No Memory available Error\n");
        exit(0);
    }
    temp->data = value;
    temp->priority = priority;
    temp->link = NULL;
    if (*rear == NULL) /* This is the first node */
    {
        *rear = temp;
        *front = *rear;
    }
    else
    {
        if ((*front)->priority < priority)
        /* the element to be inserted has highest priority hence should be the first element*/
        {
            temp->link = *front;
            *front = temp;
        }
        else
        if ((*rear)->priority > priority)
        /* the element to be inserted has lowest priority hence should be the last element*/
        {
            (*rear)->link = temp;
            *rear = temp;
        }
        else
        {
            temp1 = *front;
            while ((temp1->link)->priority >= priority)
            /* find the position and insert the new element */
```
