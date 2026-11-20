

## 将队列实现为数组

在给出将队列作为抽象数据类型（ADT）实现的类定义之前，我们需要决定实现队列需要多少个成员变量。当然，我们需要一个数组来存储队列元素，需要变量 queueFront 和 queueRear 来跟踪队列的第一个和最后一个元素，还需要变量 maxQueueSize 来指定队列的最大大小。因此，我们至少需要四个成员变量。

在编写实现队列操作的算法之前，我们需要决定如何使用 queueFront 和 queueRear 来访问队列元素。queueFront 和 queueRear 如何指示队列是空还是满？假设 queueFront 给出队列第一个元素的索引，queueRear 给出队列最后一个元素的索引。要向队列添加元素，首先将 queueRear 推进到下一个数组位置，然后将元素添加到 queueRear 指向的位置。要从队列删除元素，首先检索 queueFront 指向的元素，然后将 queueFront 推进到队列的下一个元素。因此，每次 deleteQueue 操作后 queueFront 会改变，每次 addQueue 操作后 queueRear 会改变。

让我们看看当 deleteQueue 操作后 queueFront 发生变化、addQueue 操作后 queueRear 发生变化时会发生什么。假设存储队列元素的数组大小为 100。

```
addQueue (Queue, 'A');
```

最初，队列为空。执行以下操作后：

数组如图 17-26 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1268_0.png)

图 17-26 第一次 addQueue 操作后的队列

再执行两次 addQueue 操作后：

```
addQueue (Queue, 'B');
addQueue (Queue, 'C');
```

数组如图 17-27 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1269_0.png)

图 17-27 再执行两次 addQueue 操作后的队列

现在考虑 deleteQueue 操作：

```
deleteQueue();
```

执行此操作后，包含队列的数组如图 17-28 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1269_1.png)

图 17-28 deleteQueue 操作后的队列

这种队列设计可行吗？假设 A 表示向队列添加元素（即 addQueue），D 表示从队列删除元素（即 deleteQueue）。考虑以下操作序列：

```
AAADADADADADADA...
```

此操作序列最终会将索引 queueRear 指向数组的最后一个位置，从而给人队列已满的印象。然而，队列中只有两三个元素，且数组的前部是空的（见图 17-29）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1269_2.png)

图 17-29 操作序列 AAADADADADA... 后的队列

解决此问题的一个方案是：当队列溢出到尾部（即 queueRear 指向数组的最后一个位置）时，我们可以检查索引 queueFront 的值。如果 queueFront 的值表明数组前部有空间，那么当 queueRear 到达数组的最后一个位置时，我们可以将所有队列元素向数组的第一个位置滑动。如果队列大小非常小，此方案效果良好；否则，程序可能运行得更慢。

解决此问题的另一个方案是假设数组是循环的——即第一个数组位置紧随最后一个数组位置之后（见图 17-30）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1270_0.png)

图 17-30 循环队列

我们将包含队列的数组视为循环数组，尽管我们将像以前一样绘制存储队列元素的数组图。

假设我们有如图 17-31(a) 所示的队列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1270_1.png)

图 17-31 add 操作前后的队列

执行 addQueue (Queue, 'Z'); 操作后，队列如图 17-31(b) 所示。

因为包含队列的数组是循环的，我们可以使用以下语句将 queueRear（queueFront）推进到下一个数组位置：

```
queueRear = (queueRear + 1) % maxQueueSize;
```

如果 queueRear < maxQueueSize - 1，则 queueRear + 1 <= maxQueueSize - 1，因此 (queueRear + 1) % maxQueueSize = queueRear + 1。如果 queueRear == maxQueueSize - 1（即 queueRear 指向数组的最后一个位置），则 queueRear + 1 == maxQueueSize，因此 (queueRear + 1) % maxQueueSize = 0。在这种情况下，queueRear 将被设置为 0，即数组的第一个位置。

这种队列设计似乎运行良好。在编写实现队列操作的算法之前，请考虑以下两种情况。

情况 1：假设经过某些操作后，包含队列的数组如图 17-32(a) 所示。

![](img/aa84ba351d82a9d82a66bc1df372151c_1271_0.png)

图 17-32 delete 操作前后的队列

执行 deleteQueue(); 操作后，生成的数组如图 17-32(b) 所示。

情况 2：现在让我们考虑图 17-33(a) 所示的队列。

![](img/aa84ba351d82a9d82a66bc1df372151c_1271_1.png)

图 17-33 add 操作前后的队列

执行 addQueue(Queue, 'Z'); 操作后，生成的数组如图 17-33(b) 所示。

图 17-32(b) 和 17-33(b) 中的数组具有相同的 `queueFront` 和 `queueRear` 值。然而，图 17-32(b) 中的生成数组表示空队列，而图 17-33(b) 中的生成数组表示满队列。这种最新的队列设计提出了另一个问题：如何区分空队列和满队列。

此问题有多种解决方案。一个方案是保留一个计数。除了成员变量 `queueFront` 和 `queueRear` 之外，我们还需要另一个变量 count 来实现队列。每当向队列添加新元素时，count 的值就会递增；每当从队列移除元素时，count 的值就会递减。在这种情况下，函数 `initializeQueue` 将 count 初始化为 0。如果队列的用户经常需要知道队列中的元素数量，此方案非常有用。

另一个方案是让 `queueFront` 指向队列第一个元素*前面*的数组位置的索引，而不是（实际）第一个元素本身的索引。在这种情况下，假设 `queueRear` 仍然指示队列中最后一个元素的索引，如果 `queueFront == queueRear`，则队列为空。在此方案中，索引 `queueFront` 指示的槽位（即第一个真实元素前面的槽位）被保留。如果下一个可用空间是 `queueFront` 指示的特殊保留槽位，则队列将满。最后，因为由 `queueFront` 指示的数组位置要保持为空，如果数组大小为 100，则队列中可以存储 99 个元素（见图 17-34）。

![](img/aa84ba351d82a9d82a66bc1df372151c_1272_0.png)

图 17-34 带有保留槽位的存储队列元素的数组

让我们使用第一个方案来实现队列。也就是说，我们使用变量 count 来指示队列是空还是满。以下类实现了抽象 `class queueADT` 的函数。因为数组可以动态分配，我们将留给用户指定实现队列的数组大小。数组的默认大小为 100。

```
template <class Type>
class queueType: public queueADT<Type>
{
public:
    const queueType<Type>& operator=(const queueType<Type>&);
    //Overload the assignment operator.

    bool isEmptyQueue() const;
    //Function to determine whether the queue is empty.
    //Postcondition: Returns true if the queue is empty,
    //               otherwise returns false.

    bool isFullQueue() const;
    //Function to determine whether the queue is full.
    //Postcondition: Returns true if the queue is full,
    //               otherwise returns false.

    void initializeQueue();
    //Function to initialize the queue to an empty state.
    //Postcondition: The queue is empty.

    Type front() const;
    //Function to return the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //               terminates; otherwise, the first
    //               element of the queue is returned.

    Type back() const;
    //Function to return the last element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: If the queue is empty, the program
    //               terminates; otherwise, the last
    //               element of the queue is returned.

    void addQueue(const Type& queueElement);
    //Function to add queueElement to the queue.
    //Precondition: The queue exists and is not full.
    //Postcondition: The queue is changed and queueElement
    //               is added to the queue.

    void deleteQueue();
    //Function to remove the first element of the queue.
    //Precondition: The queue exists and is not empty.
    //Postcondition: The queue is changed and the first
    //               element is removed from the queue.

    queueType(int queueSize = 100);
    //Constructor

    queueType(const queueType<Type>& otherQueue);
    //Copy constructor

    ~queueType();
    //Destructor

private:
    int maxQueueSize; //variable to store the maximum queue size
    int count;        //variable to store the number of
                      //elements in the queue
    int queueFront;   //variable to point to the first
                      //element of the queue
    int queueRear;    //variable to point to the last
                      //element of the queue
    Type *list;       //pointer to the array that holds
                      //the queue elements
};
```

