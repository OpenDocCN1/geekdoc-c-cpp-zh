# Queue Using Array

![](bbox=[0.3, 0.14, 0.68, 0.2])

![](bbox=[0.3, 0.25, 0.7, 0.4])

# Example 9.1:

```
#define SIZE 100
#define ERROR_VALUE -999
typedef struct Queue_t {
    int front;
    int back;
    int size;
    int data[SIZE];
} Queue;
```

```
void QueueInitialize(Queue* que)
{
    que->back = 0;
    que->front = 0;
    que->size = 0;
}
```

```
int QueueIsEmpty(Queue* que)
{
    return que->size == 0;
}
```