```
#include <iostream>
#define TRUE 1
#define FALSE 0
class DynIntQueue
{
private:
struct QueueNode
{
int value;
QueueNode *next;
};
QueueNode *front;
QueueNode *rear;
};
public:
// Constructor and Destructor.
DynIntQueue();
~DynIntQueue();
// Member functions.
void enqueue(int);
void dequeue(int &);
bool isEmpty() const;
void clear();
};
// These track the front and rear of the queue.
QueueNode *front;
QueueNode *rear;
};
```