```
// Erase the element (and ignore the return value).
m_elements.erase(it);

// Now reset our iterator to make sure it is valid.
m_nextElement = begin(m_elements) + newPos;

return;
}
}
```

```
template <typename T> T& RoundRobin<T>::getNext()
{
    // First, make sure there are elements.
    if (m_elements.empty()) {
        throw std::out_of_range { "No elements in the list" };
    }

    // Store the current element which we need to return.
    auto& toReturn { *m_nextElement };

    // Increment the iterator modulo the number of elements.
    ++m_nextElement;
    if (m_nextElement == end(m_elements)) { m_nextElement = begin(m_elements); }

    // Return a reference to the element.
    return toReturn;
}
```

Here's a simple implementation of a scheduler that uses the RoundRobin class template, with comments explaining the code:

```
// Basic Process class.
class Process final
{
public:
    // Constructor accepting the name of the process.
    explicit Process(string name) : m_name { move(name) } {}

    // Lets a process perform its work for the duration of a time slice.
    void doWorkDuringTimeSlice()
    {
        println("Process {} performing work during time slice.", m_name);
        // Actual implementation omitted.
    }

    // Needed for the RoundRobin::remove() member function to work.
    bool operator==(const Process&) const = default; // = default since C++20.
private:
    string m_name;
};
```