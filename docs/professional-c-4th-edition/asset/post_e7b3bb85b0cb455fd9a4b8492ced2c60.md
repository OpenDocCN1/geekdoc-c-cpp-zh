
```cpp
// Client can give a hint as to the number of expected elements for
// increased efficiency.
RoundRobin(size_t numExpected = 0);
virtual ~RoundRobin() = default;

// Prevent assignment and pass-by-value
RoundRobin(const RoundRobin& rhs) = delete;
RoundRobin& operator=(const RoundRobin& rhs) = delete;

// Explicitly default a move constructor and move assignment operator
RoundRobin(RoundRobin&& rhs) = default;
RoundRobin& operator=(RoundRobin&& rhs) = default;

// Appends element to the end of the list. May be called
// between calls to getNext().
void add(const T& element);

// Removes the first (and only the first) element
// in the list that is equal (with operator==) to element.
// May be called between calls to getNext().
void remove(const T& element);

// Returns the next element in the list, starting with the first,
// and cycling back to the first when the end of the list is
// reached, taking into account elements that are added or removed.
T& getNext();

private:
    std::vector<T> mElements;
    typename std::vector<T>::iterator mCurrentElement;
};
```

As you can see, the public interface is straightforward: only three methods plus the constructor and destructor. The resources are stored in the vector called mElements. The iterator mCurrentElement always refers to the element that will be returned with the next call to getNext(). If getNext() hasn't been called yet, mCurrentElement is equal to begin(mElements). Note the use of the typename keyword in front of the line declaring mCurrentElement. So far, you have only seen that keyword used to specify template parameters, but there is another use for it. You must specify typename explicitly whenever you access a type based on one or more template parameters. In this case, the template parameter T is used to access the iterator type. Thus, you must specify typename. This is another example of arcane C++ syntax.

The class also prevents assignment and pass-by-value because of the mCurrentElement data member. To make assignment and pass-by-value work, you would have to implement an assignment operator and copy constructor and make sure mCurrentElement is valid in the destination object.

The implementation of the RoundRobin class follows with comments explaining the code. Note the use of reserve() in the constructor, and the extensive use of iterators in add(), remove(), and getNext(). The trickiest aspect is handling mCurrentElement in the add() and remove() methods.

```cpp
template <typename T> RoundRobin<T>::RoundRobin(size_t numExpected)
{
    // If the client gave a guideline, reserve that much space.
    mElements.reserve(numExpected);

    // Initialize mCurrentElement even though it isn't used until
    // there's at least one element.
    mCurrentElement = begin(mElements);
}
```

```cpp
template <typename T> void RoundRobin<T>::add(const T& element)
{
    // Even though we add the element at the end, the vector could
    // reallocate and invalidate the mCurrentElement iterator with
    // the push_back() call. Take advantage of the random-access
    // iterator features to save our spot.
    int pos = mCurrentElement - begin(mElements);

    // Add the element.
    mElements.push_back(element);

    // Reset our iterator to make sure it is valid.
    mCurrentElement = begin(mElements) + pos;
}
```

```cpp
template <typename T> void RoundRobin<T>::remove(const T& element)
{
    for (auto it = begin(mElements); it != end(mElements); ++it) {
        if (*it == element) {
            // Removing an element invalidates the mCurrentElement iterator
            // if it refers to an element past the point of the removal.
            // Take advantage of the random-access features of the iterator
            // to track the position of the current element after removal.
            int newPos;

            if (mCurrentElement == end(mElements) - 1 &&
                mCurrentElement == it) {
                // mCurrentElement refers to the last element in the list,
                // and we are removing that last element, so wrap back to
                // the beginning.
                newPos = 0;
            } else if (mCurrentElement < it) {
                // Otherwise, if mCurrentElement is before or at the one
                // we're removing, the new position is the same as before.
                newPos = mCurrentElement - begin(mElements);
            } else {
                // Otherwise, it's one less than before.
                newPos = mCurrentElement - begin(mElements) - 1;
            }

            // Erase the element (and ignore the return value).
            mElements.erase(it);

            // Now reset our iterator to make sure it is valid.
            mCurrentElement = begin(mElements) + newPos;

            return;
        }
    }
}
```

```cpp
template <typename T> T& RoundRobin<T>::getNext()
{
    // First, make sure there are elements.
    if (mElements.empty()) {
        throw std::out_of_range("No elements in the list");
    }

    // Store the current element which we need to return.
    auto& toReturn = *mCurrentElement;

    // Increment the iterator modulo the number of elements.
    ++mCurrentElement;
    if (mCurrentElement == end(mElements)) {
        mCurrentElement = begin(mElements);
    }

    // Return a reference to the element.
    return toReturn;
}
```

Here's a simple implementation of a scheduler that uses the RoundRobin class template, with comments explaining the code:

```cpp
// Simple Process class.
class Process final
{
public:
    // Constructor accepting the name of the process.
    Process(string_view name) : mName(name) {}

    // Implementation of doWorkDuringTimeSlice() would let the process
    // perform its work for the duration of a time slice.
    // Actual implementation omitted.
    void doWorkDuringTimeSlice()
    {
        cout << "Process " << mName
             << " is performing work during time slice." << endl;
    }

    // Needed for the RoundRobin::remove() method to work.
    bool operator==(const Process& rhs)
    {
        return mName == rhs.mName;
    }

private:
    string mName;
};
```

```cpp
// Simple round-robin based process scheduler.
class Scheduler final
{
public:
    // Constructor takes a vector of processes.
    Scheduler(const vector<Process>& processes);

    // Selects the next process using a round-robin scheduling
    // algorithm and allows it to perform some work during
    // this time slice.
    void scheduleTimeSlice();

    // Removes the given process from the list of processes.
    void removeProcess(const Process& process);
private:
    RoundRobin<Process> mProcesses;
};
```

```cpp
Scheduler::Scheduler(const vector<Process>& processes)
{
    // Add the processes
    for (auto& process : processes) {
        mProcesses.add(process);
    }
}
```

```cpp
void Scheduler::scheduleTimeSlice()
{
    try {
        mProcesses.getNext().doWorkDuringTimeSlice();
    } catch (const out_of_range&) {
        cerr << "No more processes to schedule." << endl;
    }
}
```

```cpp
void Scheduler::removeProcess(const Process& process)
{
    mProcesses.remove(process);
}
```

```cpp
int main()
{
    vector<Process> processes = { Process("1"), Process("2"), Process("3") };
    Scheduler scheduler(processes);
    for (int i = 0; i < 4; ++i)
        scheduler.scheduleTimeSlice();

    scheduler.removeProcess(processes[1]);
    cout << "Removed second process" << endl;

    for (int i = 0; i < 4; ++i)
        scheduler.scheduleTimeSlice();

    return 0;
}
```

The output should be as follows:

```
Process 1 performing work during time slice.
Process 2 performing work during time slice.
Process 3 performing work during time slice.
Process 1 performing work during time slice.
Removed second process
Process 3 performing work during time slice.
Process 1 performing work during time slice.
Process 3 performing work during time slice.
Process 1 performing work during time slice.
```

## The vector<bool> Specialization

The C++ standard requires a partial specialization of vector for bools, with the intention that it optimizes space allocation by "packing" the Boolean values. Recall that a bool is either true or false, and thus could be represented by a single bit, which can take on exactly two values. C++ does not have a native type that stores exactly one bit. Some compilers represent a Boolean value with a type the same size as a char, other compilers use an int. The vector<bool> specialization is supposed to store the "array of bools" in single bits, thus saving space.

> NOTE You can think of the vector<bool> as a bit-field instead of a vector.
> The bitset container described later in this chapter provides a more full-featured bit-field implementation than does vector<bool>. However, the benefit of vector<bool> is that it can change size dynamically.

In a half-hearted attempt to provide some bit-field routines for vector<bool>, there is one additional method: flip(). This method can be called either on the container—in which case it complements all the elements in the container—or on a single reference returned from operator[] or a similar method, in which case it complements that single element.

At this point, you should be wondering how you can call a method on a reference to bool. The answer is that you can't. The vector<bool> specialization actually defines a class called reference that serves as a proxy for the underlying bool (or bit). When you call operator[], at (), or a similar method, then vector<bool> returns a reference object, which is a proxy for the real bool.

> WARNING The fact that references returned from vector<bool> are really proxies means that you can't take their addresses to obtain pointers to the actual elements in the container.

In practice, the little amount of space saved by packing bools hardly seems worth the extra effort. Even worse, accessing and modifying elements in a vector<bool> is much slower than, for example, in a vector<int>. Many C++ experts recommend avoiding vector<bool> in favor of the bitset. If you do need a dynamically sized bit field, then it's recommended to use something like vector<std::int_fast8_t> or vector<unsigned char>. The std::int_fast8_t type is defined in <cstdint>. It is a signed integer type for which the compiler has to use the fastest integer type it has that is at least 8 bits.
