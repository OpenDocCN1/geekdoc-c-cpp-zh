

- 4. 使用数组实现栈的缺点是：
  - (a) 栈不能增长
  - (b) 栈可以增长
  - (c) 即使栈为空，数组也不能增长
  - (d) 数组可以无限增长

- 5. 后缀表达式用于表达式求值。（判断题）

## 14.5 作为抽象数据类型的队列

队列也是一种元素列表，允许在一端进行插入（称为 rear，即队尾），在另一端进行删除（称为 front，即队头）。这意味着队列中元素的删除顺序与元素插入队列的顺序相同。因此，队列数据结构表现出 FIFO（先进先出）属性。插入和删除分别是用于向队列插入元素和从队列删除元素的操作。图 14.3 显示了 insert 和 delete 操作对队列的影响。最初，front 和 rear 均初始化为 -1。

![](img/c7b2cbb2f955507c006f5e692cf7124e_349_0.png)

图 14.3: 队列操作

### 14.5.1 队列的数组实现

当使用数组实现队列时，insert 和 delete 操作是通过数组可用的操作来实现的。数组实现的局限在于，队列无法根据要求动态增长和收缩。

### 程序 14.5：这里展示了一个使用数组实现队列的完整 C 程序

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

### 14.5.2 使用链表表示法实现队列

最初，列表为空，因此 front 和 rear 指针均为 NULL。insert 函数创建一个新节点，将新数据值放入其中，将其附加到现有列表，并使 rear 指针指向它。delete 函数检查队列是否为空，如果不为空，则获取 front 指向的节点的数据值，推进 front，并释放已检索数据值的节点的存储空间。

如果使用上述策略创建包含四个数据值（10、20、30 和 40）的队列，则队列将如图 14.4 所示创建。

![](img/c7b2cbb2f955507c006f5e692cf7124e_353_0.png)

图 14.4: 链式队列

### 程序 14.6：这里展示了一个使用链表实现队列的完整 C 程序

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

### 14.5.3 循环队列

之前实现的问题是，即使有相当一部分空间空闲，insert 函数也会发出队列已满的信号。这是因为队列有向右移动的趋势，除非‘front’赶上‘rear’并且两者在删除过程中再次重置为 0。为了解决这个问题，每次删除时都需要将数组元素向左移动一位。但这会使删除过程变得低效。因此，解决这个问题的高效方法是将数组视为循环数组，如图 14.5 所示。最初，front 和 rear 均初始化为 0。

![](img/c7b2cbb2f955507c006f5e692cf7124e_357_0.png)

图 14.5: 循环队列

### 程序 14.7：这里展示了一个实现循环队列的完整 C 程序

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

### 14.5.4 队列的应用

队列数据结构的一个应用是操作系统调度器所需维护的优先级队列的实现。这是一种每个元素都有优先级值的队列，元素需要按优先级递减的顺序插入队列。这需要更改用于向队列插入元素的函数。delete 函数不需要更改。

### 程序 14.8：这里展示了一个实现优先级队列的完整 C 程序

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

