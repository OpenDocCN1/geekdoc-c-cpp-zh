

private:
 int numOfServers;
 serverType *servers;
};

图 17-38 显示了类 serverListType 的 UML 类图。

![](img/aa84ba351d82a9d82a66bc1df372151c_1293_0.png)

图 17-38 类 serverListType 的 UML 类图

以下是类 serverListType 的成员函数定义。构造函数和析构函数的定义非常直接。

```cpp
serverListType::serverListType(int num)
{
    numOfServers = num;
    servers = new serverType[num];
}
```

```cpp
serverListType::~serverListType()
{
    delete [] servers;
}
```

函数 getFreeServerID 搜索服务器列表。如果找到空闲服务器，则返回该服务器的 ID；否则，返回值 -1，这表示所有服务器都忙。该函数的定义如下：

```cpp
int serverListType::getFreeServerID() const
{
    int serverID = -1;

    int i;

    for (i = 0; i < numOfServers; i++)
        if (servers[i].isFree())
    {
        serverID = i;
        break;
    }
    return serverID;
}
```

函数 getNumberOfBusyServers 搜索服务器列表并确定并返回忙服务器的数量。该函数的定义如下：

```cpp
int serverListType::getNumberOfBusyServers() const
{
    int busyServers = 0;
    int i;
    for (i = 0; i < numOfServers; i++)
        if (!servers[i].isFree())
            busyServers++;
    return busyServers;
}
```

函数 setServerBusy 将服务器设置为忙。该函数被重载。要设置为忙的服务器的 serverID 作为参数传递给此函数。一个函数根据参数 tTime 设置服务器的事务时间；另一个函数使用对象 cCustomer 中存储的事务时间来设置它。事务时间后来需要用于确定平均等待时间。这些函数的定义如下：

```cpp
void serverListType::setServerBusy(int serverID,
                                   customerType cCustomer,
                                   int tTime)
{
    servers[serverID].setBusy();
    servers[serverID].setTransactionTime(tTime);
    servers[serverID].setCurrentCustomer(cCustomer);
}
```

```cpp
void serverListType::setServerBusy(int serverID,
                                   customerType cCustomer)
{
    int time;
    time = cCustomer.getTransactionTime();
    servers[serverID].setBusy();
    servers[serverID].setTransactionTime(time);
    servers[serverID].setCurrentCustomer(cCustomer);
}
```

函数 updateServers 的定义非常直接。从第一个服务器开始，它搜索服务器列表中的忙服务器。当找到忙服务器时，其 transactionTime 递减 1。如果 transactionTime 降至零，则服务器设置为空闲。如果忙服务器的 transactionTime 降至零，则该服务器正在服务的客户的事务完成。如果与 outFile 对应的实际参数是 cout，则一条指示哪个客户已被服务的消息将打印在屏幕上，连同客户的离开时间。否则，输出将发送到用户指定的文件。该函数的定义如下：

```cpp
void serverListType::updateServers(ostream& outFile)
{
    int i;

    for (i = 0; i < numOfServers; i++)
        if (!servers[i].isFree())
        {
            servers[i].decreaseTransactionTime();

            if (servers[i].getRemainingTransactionTime() == 0)
            {
                outFile << "From server number " << (i + 1)
                        << " customer number "
                        << servers[i].getCurrentCustomerNumber()
                        << "\n"
                        << " departed at time unit "
                        << servers[i].getCurrentCustomerArrivalTime()
                        + servers[i].getCurrentCustomerWaitingTime()
                        + servers[i].getCurrentCustomerTransactionTime()
                        << endl;
                servers[i].setFree();
            }
        }
}
```

## 等待客户队列

当客户到达时，他或她会去队列的末尾。当服务器可用时，队列前面的客户离开去进行事务。每个时间单位后，队列中每个客户的等待时间增加 1。本章设计的 ADT queueType 具有实现队列所需的所有操作，除了将队列中每个客户的等待时间增加一个时间单位的操作之外。我们将从类 queueType 派生一个类 waitingCustomerQueueType 并添加额外操作以实现客户队列。类 waitingCustomerQueueType 的定义如下：

```cpp
class waitingCustomerQueueType: public queueType<customerType>
{
public:
    waitingCustomerQueueType(int size = 100);
    //Constructor
    //Postcondition: The queue is initialized according to
    // the parameter size. The value of size
    // is passed to the constructor of queueType.
    //

    void updateWaitingQueue();
    //Function to increment the waiting time of each
    //customer in the queue by one time unit.
};
```

> 注意 注意类 waitingCustomerQueueType 从类 queueType 派生，该类使用数组实现队列。您也可以从类 linkedQueueType 派生，该类使用链表实现队列。我们将详细内容作为练习留给您。

接下来给出成员函数的定义。构造函数的定义如下：

```cpp
waitingCustomerQueueType::waitingCustomerQueueType(int size)
    : queueType<customerType>(size)
{
}
```

函数 updateWaitingQueue 将队列中每个客户的等待时间增加一个时间单位。类 waitingCustomerQueueType 从类 queueType 派生。因为 queueType 的成员变量是私有的，函数 updateWaitingQueue 无法直接访问队列的元素。访问队列元素的唯一方法是使用 deleteQueue 操作。增加等待时间后，可以使用 addQueue 操作将元素放回队列。

addQueue 操作将元素插入队列末尾。如果我们对队列中的每个元素执行 deleteQueue 操作，然后执行 addQueue 操作，那么最终前面的元素又会变成前面的元素。鉴于每个 deleteQueue 操作后都跟随一个 addQueue 操作，我们如何确定队列中的所有元素都已处理？我们不能在队列上使用 isEmptyQueue 或 isFullQueue 操作，因为队列永远不会为空或已满。

解决此问题的一个方案是创建一个临时队列。原始队列中的每个元素都被移除、处理并插入到临时队列中。当原始队列变为空时，队列中的所有元素都已处理。然后，我们可以将元素从临时队列复制回原始队列。但是，此方案要求我们使用额外的内存空间，这可能非常可观。此外，如果队列很大，则需要额外的计算机时间将元素从临时队列复制回原始队列。让我们看看另一个方案。

在第二个方案中，在开始更新队列元素之前，我们可以插入一个等待时间为 -1 的虚拟客户。在更新过程中，当我们到达等待时间为 -1 的客户时，可以停止更新过程而不处理等待时间为 -1 的客户。如果我们不处理等待时间为 -1 的客户，则该客户将从队列中移除，在处理完队列中的所有元素后，队列将不包含额外元素。此方案不要求我们创建临时队列，因此不需要额外的计算机时间将元素复制回原始队列。我们将使用此方案来更新队列。因此，函数 updateWaitingQueue 的定义如下：

```cpp
void waitingCustomerQueueType::updateWaitingQueue()
{
    customerType cust;
    cust.setWaitingTime(-1);
    int wTime = 0;
    addQueue(cust);
    while (wTime != -1)
    {
        cust = front();
        deleteQueue();
        wTime = cust.getWaitingTime();
        if (wTime == -1)
            break;
        cust.incrementWaitingTime();
        addQueue(cust);
    }
}
```

## 主程序

要运行模拟，我们首先需要获取以下信息：

- 模拟应运行的时间单位数。假设每个时间单位为一分钟。
- 服务器数量。
- 服务一个客户所需的时间量——即事务时间。
- 客户到达之间的大致时间。

这些信息称为模拟参数。通过更改这些参数的值，我们可以观察系统性能的变化。我们可以编写一个函数 setSimulationParameters，以提示用户指定这些值。该函数的定义如下：

```cpp
void setSimulationParameters(int& time, int& numOfServers,
                             int& transTime,
                             int& tBetweenCArrival)
{
    cout << "Enter the simulation time: ";
    cin >> time;
    cout << endl;
}
```

