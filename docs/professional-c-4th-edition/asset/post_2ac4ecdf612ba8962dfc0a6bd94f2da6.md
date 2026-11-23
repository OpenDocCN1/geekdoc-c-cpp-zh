
template <typename T>
class PacketBuffer {
public:
    PacketBuffer(size_t maxSize = 0);

    virtual ~PacketBuffer() = default;

    // Stores a packet in the buffer.
    // Returns false if the packet has been discarded because
    // there is no more space in the buffer, true otherwise.
    bool bufferPacket(const T& packet);

    // Returns the next packet. Throws out_of_range
    // if the buffer is empty.
    T getNextPacket();

private:
    std::deque<T> mPackets;
    size_t mMaxSize;
};

template <typename T> PacketBuffer<T>::PacketBuffer(size_t maxSize = 0)
: mMaxSize(maxSize)
{
}

template <typename T> bool PacketBuffer<T>::bufferPacket(const T& packet)
{
    if (mMaxSize > 0 && mPackets.size() == mMaxSize) {
        // No more space. Drop the packet.
        return false;
    }

    mPackets.push_back(packet);

    return true;
}

template <typename T> T PacketBuffer<T>::getNextPacket()
{
    if (mPackets.empty()) {
        throw std::out_of_range("Buffer is empty");
    }

    // Retrieve the head element
    T temp = mPackets.front();
    // Pop the head element
    mPackets.pop_front();
    // Return the head element
    return temp;
}

A practical application of this class would require multiple threads. C++ provides synchronization classes to allow thread-safe access to shared objects. Without explicit synchronization, no Standard Library object can be used safely from multiple threads when at least one of the threads modifies the object. Synchronization is discussed in Chapter 23. The focus in this example is on the queue class, so here is a single-threaded example of using the PacketBuffer:

class IPacket final
{
public:
    IPacket(int id) : mID(id) {}
    int getID() const { return mID; }

private:
    int mID;
};

int main()
{
    PacketBuffer<IPacket> ipPackets(3);

    // Add 4 packets
    for (int i = 1; i <= 4; ++i) {
        if (!ipPackets.buffer(IPacket(i))) {
            std::cout << "Packet " << i << " dropped (queue is full)." << std::endl;
        }
    }

    while (true) {
        try {
            IPacket packet = ipPackets.getNextPacket();
            std::cout << "Processing packet " << packet.getID() << std::endl;
        } catch (const std::out_of_range&) {
            std::cout << "Queue is empty." << std::endl;
            break;
        }
    }

    return 0;
}

The output of this program is as follows:
Packet 4 dropped (queue is full).
Processing packet 1
Processing packet 2
Processing packet 3
Queue is empty.

## priority_queue

A priority_queue is a queue that keeps its elements in sorted order. Instead of a strict FIFO ordering, the element at the head of the queue at any given time is the one with the highest priority. This element could be the oldest on the queue or the most recent. If two elements have equal priority, their relative order in the queue is undefined.

The priority_queue container adaptor is also defined in <queue>. Its template definition looks something like this (slightly simplified):

template <class T, class Container = std::vector<T>, class Compare = std::less<T>>;

It's not as complicated as it looks. You've seen the first two parameters before: T is the element type stored in the priority_queue and Container is the underlying container on which the priority_queue is adapted. The priority_queue uses vector as the default, but deque works as well. list does not work because the priority_queue requires random access to its elements. The third parameter, Compare, is trickier. As you'll learn more about in Chapter 18, less is a class template that supports comparison of two objects of type T with operator<. What this means for you is that the priority of elements in a `priority_queue` is determined according to `operator<`. You can customize the comparison used, but that’s a topic for Chapter 18. For now, just make sure that you define `operator<` appropriately for the types stored in a `priority_queue`.

> NOTE The head element of a `priority_queue` is the one with the “highest” priority; by default, this is determined according to `operator<` such that elements that are “less” than other elements have lower priority.

### priority_queue Operations

A `priority_queue` provides even fewer operations than does a queue. The `push()` and `emplace()` methods allow you to insert elements, `pop()` allows you to remove elements, and `top()` returns a `const` reference to the head element.

> WARNING `top()` returns a `const` reference even when called on a non-`const` object, because modifying the element might change its order, which is not allowed. A `priority_queue` provides no mechanism to obtain the tail element.

> WARNING `pop()` does not return the element popped. If you want to retain a copy, you must first retrieve it with `top()`.

Like a queue, a `priority_queue` supports `size()`, `empty()`, and `swap()`. However, it does not provide any comparison operators.

### priority_queue Example: An Error Correlator

Single failures on a system can often cause multiple errors to be generated from different components. A good error-handling system uses error correlation to process the most important errors first. You can use a `priority_queue` to write a very simple error correlator. Assume all error events encode their own priority. The error correlator simply sorts error events according to their priority, so that the highest-priority errors are always processed first. Here is the class definition:

```cpp
// Sample Error class with just a priority and a string error description.
class Error final
{
    public:
        Error(int priority, std::string_view errorString)
            : mPriority(priority), mErrorString(errorString) {}

        int getPriority() const { return mPriority; }
        std::string_view getErrorString() const { return mErrorString; }

private:
    int mPriority;
    std::string mErrorString;
};
bool operator<(const Error& lhs, const Error& rhs);
std::ostream& operator<<(std::ostream& os, const Error& err);
// Simple ErrorCorrelator class that returns highest priority errors first.
class ErrorCorrelator final
{
public:
    // Add an error to be correlated.
    void addError(const Error& error);
    // Retrieve the next error to be processed.
    Error getError();
private:
    std::priority_queue<Error> mErrors;
};
```

Here are the definitions of the functions and methods:

```cpp
bool operator<(const Error& lhs, const Error& rhs)
{
    return (lhs.getPriority() < rhs.getPriority());
}
```

```cpp
std::ostream& operator<<(std::ostream& os, const Error& err)
{
    os << err.getErrorString() << " (priority " << err.getPriority() << ")";
    return os;
}
```

```cpp
void ErrorCorrelator::addError(const Error& error)
{
    mErrors.push(error);
}
```

```cpp
Error ErrorCorrelator::getError()
{
    // If there are no more errors, throw an exception.
    if (mErrors.empty())
    {
        throw std::out_of_range("No more errors.");
    }
    // Save the top element.
    Error top = mErrors.top();
    // Remove the top element.
    mErrors.pop();
    // Return the saved element.
    return top;
}
```

Here is a simple unit test showing how to use the ErrorCorrelator. Realistic use would require multiple threads so that one thread adds errors, while another processes them. As mentioned earlier with the queue example, this requires explicit synchronization, which is only discussed in Chapter 23.

```cpp
ErrorCorrelator ec;
ec.addError(Error(3, "Unable to read file"));
ec.addError(Error(1, "Incorrect entry from user"));
ec.addError(Error(10, "Unable to allocate memory!"));

while (true) {
    try {
        Error e = ec.getError();
        std::cout << e << std::endl;
    } catch (const std::out_of_range&) {
        std::cout << "Finished processing errors" << std::endl;
        break;
    }
}
```

The output of this program is as follows:

```
Unable to allocate memory! (priority 10)
Unable to read file (priority 3)
Incorrect entry from user (priority 1)
Finished processing errors
```

## stack

A stack is almost identical to a queue, except that it provides first-in, last-out (FILO) semantics, also known as last-in, first-out (LIFO), instead of FIFO. It is defined in the <stack> header file. The template definition looks like this:

template <class T, class Container = std::deque<T>> class stack;

You can use vector, list, or deque as the underlying container for the stack.

### stack Operations

Like the queue, the stack provides push(), emplace(), and pop(). The difference is that push() adds a new element to the top of the stack, “pushing down” all elements inserted earlier, and pop() removes the element from the top of the stack, which is the most recently inserted element. The top() method returns a const reference to the top element if called on a const object, and a non-const reference if called on a non-const object.

> WARNING pop() does not return the element popped. If you want to retain a copy, you must first retrieve it with top().

The stack supports empty(), size(), swap(), and the standard comparison operators.

### stack Example: Revised Error Correlator

You can rewrite the previous ErrorCorrelator class so that it gives out the most recent error instead of the one with the highest priority. The only change required is to change mErrors from a priority_queue to a stack. With this change, the errors are distributed in LIFO order instead
