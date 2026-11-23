
PacketBuffer<T>::PacketBuffer(size_t maxSize/* = 0 */)
    : mMaxSize(maxSize)
{
}

template <typename T>
bool PacketBuffer<T>::bufferPacket(const T& packet)
{
    if (mMaxSize > 0 && mPackets.size() == mMaxSize) {
        // No more space. Drop the packet.
        return false;
    }
    mPackets.push(packet);
    return true;
}

template <typename T>
T PacketBuffer<T>::getNextPacket() throw(std::out_of_range)
{
    if (mPackets.empty()) {
        throw std::out_of_range("Buffer is empty.");
    }
    // retrieve the head element
    T temp = mPackets.front();
    // pop the head element
    mPackets.pop();
    // return the head element
    return temp;
}
```

Code snippet from PacketBuffer\PacketBuffer.h

A practical application of this class would require multiple threads. C++11 provides synchronization classes to allow thread-safe access to shared objects. Without explicit synchronization provided by the programmer, no STL container can be used safely in multiple threads. Synchronization is discussed in Chapter 22. However, here is a quick single-threaded example of the PacketBuffer:

![](img/54b594caaf7430c479dc1b5dd490a4e6_454_0.png)

```
class IPacket
{
public:
    IPacket(int id) : mID(id) {}
    int getID() const { return mID; }
protected:
    int mID;
};

int main()
{
    PacketBuffer<IPacket> ipPackets(3);
    // Add 4 packets
    for (int i = 1; i < 4; ++i) {
        if (!ipPackets.bufferPacket(IPacket(i)))
            cout << "Packet " << i << " dropped (queue is full)." << endl;
    }
    while (true) {
        try {
            IPacket packet = ipPackets.getNextPacket();
            cout << "Processing packet " << packet.getID() << endl;
        } catch (const std::out_of_range&) {
            cout << "Queue is empty." << endl;
            break;
        }
    }
    return 0;
}
```

Code snippet from PacketBuffer/PacketBufferTest.cpp

The output of this program is as follows:

```
Packet 4 dropped (queue is full).
Processing packet 1
Processing packet 2
Processing packet 3
Queue is empty.
```

## priority_queue

A priority queue is a queue that keeps its elements in sorted order. Instead of a strict FIFO ordering, the element at the head of the queue at any given time is the one with the highest priority. This element could be the oldest on the queue or the most recent. If two elements have equal priority, their relative order in the queue is FIFO.

The STL priority_queue container adapter is also defined in <queue>. Its template definition looks something like this (slightly simplified):

```
template <class T, class Container = vector<T>,
class Compare = less<T> >;
```

It's not as complicated as it looks. You've seen the first two parameters before: T is the element type stored in the priority_queue and Container is the underlying container on which the priority_queue is adapted. The priority_queue uses vector as the default, but deque works as well. list does not work because the priority_queue requires random access to its elements. The third parameter, Compare, is trickier. As you'll learn more about Chapter 13, less is a class template that supports comparison of two objects of type T with operator<. What this means for you is that the priority of elements in the queue is determined according to operator<. You can customize the comparison used, but that's a topic for Chapter 13. For now, just make sure that you define operator< appropriately for the types stored in the priority_queue.

> The head element of the priority_queue is the one with the “highest” priority, by default determined according to operator< such that elements that are “less” than other elements have lower priority.

## priority_queue Operations

The priority_queue provides even fewer operations than does the queue. The push() and emplace() methods allow you to insert elements, pop() allows you to remove elements, and top() returns a const reference to the head element.

> top() returns a const reference even when called on a non-const object, because modifying the element might change its order, which is not allowed. The priority_queue provides no mechanism to obtain the tail element.

> pop() does not return the element popped. If you want to retain a copy, you must first retrieve it with top().

Like the queue, the priority_queue supports size(), empty() and swap(). However, it does not provide any comparison operators. Consult the Standard Library Reference resource on the website for details.

This interface is obviously limited. In particular, the priority_queue provides no iterator support, and it is impossible to merge two priority_queues.

## priority_queue Example: An Error Correlator

Single failures on a system can often cause multiple errors to be generated from different components. A good error-handling system uses error correlation to process the most important errors first. You can use a priority_queue to write a very simple error correlator. Assume all error events encode their own priority. This class simply sorts error events according to their priority, so that the highest-priority errors are always processed first. Here is the class definition:

![](img/54b594caaf7430c479dc1b5dd490a4e6_456_0.png)

```cpp
// Sample Error class with just a priority and a string error description.
class Error
{
public:
    Error(int priority, const std::string& errMsg)
        : mPriority(priority), mError(errMsg) {}
    int getPriority() const { return mPriority; }
    std::string getErrorString() const { return mError; }
    friend bool operator<(const Error& lhs, const Error& rhs);
    friend std::ostream& operator<<(std::ostream& os,
        const Error& err); // See Chapter 18 for details on implementing operator<<
protected:
    int mPriority;
    std::string mError;
};
// Simple ErrorCorrelator class that returns highest priority errors first.
class ErrorCorrelator
{
public:
    ErrorCorrelator() {}
    // Add an error to be correlated.
    void addError(const Error& error);
    // Retrieve the next error to be processed.
    Error getError() throw(std::out_of_range);
private:
    std::priority_queue<Error> mErrors;
};
```

Code snippet from ErrorCorrelatorPQueue\ErrorCorrelator.h

Here are the definitions of the functions and methods:

```
bool operator<(const Error& lhs, const Error& rhs)
{
    return (lhs.mPriority < rhs.mPriority);
}
ostream& operator<<(ostream& os, const Error& err)
{
    os << err.mError << " (priority " << err.mPriority << ")";
    return os;
}
void ErrorCorrelator::addError(const Error& error)
{
    mErrors.push(error);
}
Error ErrorCorrelator::getError() throw(std::out_of_range)
{
    // If there are no more errors, throw an exception.
    if (mErrors.empty())
        throw std::out_of_range("No elements!");
    // Save the top element.
    Error top = mErrors.top();
    // Remove the top element.
    mErrors.pop();
    // Return the saved element.
    return top;
}
```

Code snippet from ErrorCorrelatorPQueue\ErrorCorrelator.cpp

Here is a simple unit test showing how to use the ErrorCorrelator. Realistic use would require multiple threads so that one thread adds errors, while another processes them. As mentioned earlier with the queue example, without explicit synchronization provided by the programmer, no STL class can be used safely in multiple threads. Synchronization is discussed in Chapter 22.

```
ErrorCorrelator ec;
ec.addError(Error(3, "Unable to read file!"));
ec.addError(Error(1, "Incorrect entry from user!"));
ec.addError(Error(10, "Unable to allocate memory!"));

while (true) {
    try {
        Error e = ec.getError();
        cout << e << endl;
    } catch (const std::out_of_range&) {
        cout << "Finished processing errors" << endl;
        break;
    }
}
```

Code snippet from ErrorCorrelatorQueue\ErrorCorrelatorTest.cpp

The output of this program is as follows:

```
Unable to allocate memory! (priority 10)
Unable to read file (priority 3)
Incorrect entry from user (priority 1)
Finished processing errors
```

## stack

The stack is almost identical to the queue, except that it provides first-in, last-out (FILO) semantics, also known as last-in, first-out (LIFO), instead of FIFO. It is defined in the <stack> header file. The template definition looks like this:

```
template <class T, class Container = deque<T> > class stack;
```

You can use vector, list, or deque as the underlying model for the stack.

## stack Operations

Like the queue, the stack provides push(), emplace() and pop(). The difference is that push() adds a new element to the top of the stack, “pushing down” all elements inserted earlier, and pop() removes the element from the top of the stack, which is the most recently inserted element. The top() method returns a const reference to the top element if called on a const object and a non-const reference if called on a non-const object.

> pop() does not return the element popped. If you want to retain a copy, you must first retrieve it with top().

The stack supports empty(), size(), swap() and the standard comparison operators. See the Standard Library Reference resource on the website for details.

## stack Example: Revised Error Correlator

Suppose that you decide to rewrite the previous ErrorCorrelator class so that it gives out the most recent errors instead of those with the highest priority. You can substitute a stack for the priority_
