
我们将类 queueType 的 UML 类图作为练习留给你。（参见本章末尾的练习 34。）

接下来，我们考虑队列操作的实现。

## 空队列和满队列

如前所述，当 count == 0 时队列为空，当 count == maxQueueSize 时队列已满。因此，实现这些操作的函数如下：

```cpp
template <class Type>
bool queueType<Type>::isEmptyQueue() const
{
   return (count == 0);
} //end isEmptyQueue
```

```cpp
template <class Type>
bool queueType<Type>::isFullQueue() const
{
   return (count == maxQueueSize);
} //end isFullQueue
```

## 初始化队列

该操作将队列初始化为空状态。第一个元素添加到数组的第一个位置。因此，我们将 queueFront 初始化为 0，queueRear 初始化为 maxQueueSize - 1，count 初始化为 0（参见图 17-35）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1274_0.png)

图 17-35 空队列

函数 initializeQueue 的定义如下：

```cpp
template <class Type>
void queueType<Type>::initializeQueue()
{
   queueFront = 0;
   queueRear = maxQueueSize - 1;
   count = 0;
} //end initializeQueue
```

## 队首

该操作返回队列的第一个元素。如果队列非空，则返回索引 queueFront 指示的队列元素；否则，程序终止。

```cpp
template <class Type>
Type queueType<Type>::front() const
{
	assert(!isEmptyQueue());
	return list[queueFront];
} //end front
```

## 队尾

该操作返回队列的最后一个元素。如果队列非空，则返回索引 queueRear 指示的队列元素；否则，程序终止。

```cpp
template <class Type>
Type queueType<Type>::back() const
{
	assert(!isEmptyQueue());
	return list[queueRear];
} //end back
```

## 加入队列

接下来，我们实现 addQueue 操作。因为 queueRear 指向队列的最后一个元素，要向队列中添加新元素，我们首先将 queueRear 推进到下一个数组位置，然后将新元素添加到 queueRear 指示的数组位置。我们还将 count 加 1。因此，函数 addQueue 如下：

```cpp
template <class Type>
void queueType<Type>::addQueue(const Type& newElement)
{
	if (!isFullQueue())
	{
		queueRear = (queueRear + 1) % maxQueueSize; //use the
		//mod operator to advance queueRear
		//because the array is circular
		count++;
		list[queueRear] = newElement;
	}
	else
		cout << "Cannot add to a full queue." << endl;
} //end addQueue
```

## 删除队列

要实现 deleteQueue 操作，我们访问索引 queueFront。因为 queueFront 指向包含队列第一个元素的数组位置，为了删除第一个队列元素，我们将 count 减 1 并将 queueFront 推进到下一个队列元素。因此，函数 deleteQueue 如下：

```cpp
template <class Type>
void queueType<Type>::deleteQueue()
{
    if (!isEmptyQueue())
    {
        count--;
        queueFront = (queueFront + 1) % maxQueueSize; //use the
        //mod operator to advance queueFront
        //because the array is circular
    }
    else
        cout << "Cannot remove from an empty queue." << endl;
} //end deleteQueue
```

## 构造函数和析构函数

为了完成队列操作的实现，接下来我们考虑构造函数和析构函数的实现。构造函数从用户处获取 maxQueueSize，将变量 maxQueueSize 设置为用户指定的值，并创建大小为 maxQueueSize 的数组。如果用户未指定队列大小，构造函数使用默认值 100 来创建大小为 100 的数组。构造函数还初始化 queueFront 和 queueRear 以指示队列为空。实现构造函数的函数定义如下：

```cpp
template <class Type>
queueType<Type>::queueType(int queueSize)
{
    if (queueSize <= 0)
    {
        cout << "Size of the array to hold the queue must "
             << "be positive." << endl;
        cout << "Creating an array of size 100." << endl;

        maxQueueSize = 100;
    }
    else
        maxQueueSize = queueSize; //set maxQueueSize to
        //queueSize

    queueFront = 0; //initialize queueFront
    queueRear = maxQueueSize - 1; //initialize queueRear
    count = 0;
    list = new Type[maxQueueSize]; //create the array to
    //hold the queue elements
} //end constructor
```

存储队列元素的数组是动态创建的。因此，当队列对象超出作用域时，析构函数只需释放存储队列元素的数组所占用的内存。实现析构函数的函数定义如下：

```cpp
template <class Type>
queueType<Type>::~queueType ()
{
    delete [] list;
}
```

拷贝构造函数和重载赋值运算符的实现留作练习。（这些函数的定义与之前讨论的链表和栈类似。）

## 队列的链式实现

由于存储队列元素的数组大小是固定的，数组中只能存储有限数量的队列元素。此外，数组实现的队列要求以特殊方式处理数组，并结合索引 queueFront 和 queueRear 的值。队列的链式实现简化了数组实现中的许多特殊情况，并且由于存储队列元素的内存是动态分配的，队列永远不会满。本节讨论队列的链式实现。

因为元素在一端添加、在另一端删除，我们需要知道队列的队首和队尾。因此，我们需要两个指针 queueFront 和 queueRear 来维护队列。以下类实现了抽象类 queueADT 的函数：

```cpp
//Definition of the node
template <class Type>
struct nodeType
{
    Type info;
    nodeType<Type> *link;
};

template <class Type>
class linkedQueueType: public queueADT<Type>
{
public:
    const linkedQueueType<Type>& operator=
        //Overload the assignment operator.
    // const linkedQueueType<Type>&);

    bool isEmptyQueue() const;
    //Function to determine whether the queue is empty.
    //Postcondition: Returns true if the queue is empty,
    //               otherwise returns false.

    bool isFullQueue() const;
    //Function to determine whether the queue is full.
    //Returns true if the queue is full,
    //otherwise returns false.

    void initializeQueue();
    //Function to initialize the queue to an empty state.
    //Postcondition: queueFront = nullptr; queueRear = nullptr

    Type front() const;
    //Function to return the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //terminates; otherwise, the first element of the queue is
    //returned.

    Type back() const;
    //Function to return the last element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //terminates; otherwise, the last element of the queue is
    //returned.

    void addQueue(const Type& queueElement);
    //Function to add queueElement to the queue.
    //Precondition: The queue exists and is not full.
    //Postcondition: The queue is changed and queueElement
    //is added to the queue.

    void deleteQueue();
    //Function to remove the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: The queue is changed and the first
    //element is removed from the queue.

    linkedQueueType();
    //Default constructor
    linkedQueueType(const linkedQueueType<Type>& otherQueue);
    //Copy constructor
    ~linkedQueueType();
    //Destructor

private:
    nodeType<Type> *queueFront; //pointer to the front of
    //the queue
    nodeType<Type> *queueRear; //pointer to the rear of
    //the queue
};
```

类 linkedQueueType 的 UML 类图留作练习。（参见本章末尾的练习 35。）

接下来，我们编写类 linkedQueueType 的函数定义。

## 空队列和满队列

如果 queueFront 是 nullptr，则队列为空。存储队列元素的内存是动态分配的。因此，队列永远不会满，所以实现的函数
