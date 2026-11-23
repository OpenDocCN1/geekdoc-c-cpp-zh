```
```cpp
// Adds an entry to the ring buffer, possibly overwriting the
// oldest entry in the buffer (if the buffer is full).
template <typename... Args>
void addEntry(const Args&... args)
{
    std::ostringstream oss;
    std::print(oss, "{:L} UTC: ", std::chrono::system_clock::now());
    // Use a fold-expression; see Chapter 26.
    (oss << ... << args);
    addStringEntry(std::move(oss).str());
}

// Streams the buffer entries, separated by newlines, to outStream.
friend std::ostream& operator<<(std::ostream& outStream, RingBuffer& rb);

// Streams entries as they are added to the given stream.
// Specify nullptr to disable this feature.
// Returns the old output stream.
std::ostream* setOutput(std::ostream* newOutStream);

private:
    std::vector<std::string> m_entries;
    std::vector<std::string>::iterator m_next;

    std::ostream* m_outStream { nullptr };
    bool m_wrapped { false };

    static constexpr std::size_t DefaultNumEntries { 500 };
};
void addStringEntry(std::string entry);
```
```

# ## Ring Buffer Implementation

This implementation of the ring buffer stores a fixed number of `string` objects. This approach certainly is not the most efficient solution. Other possibilities would be to provide a fixed number of bytes of memory for the buffer. However, this implementation should be sufficient unless you're writing a high-performance application.

For multithreaded programs, it's useful to add the ID of the thread to each trace entry. Of course, the ring buffer has to be made thread-safe before using it in a multithreaded application. See Chapter 27 for multithreaded programming.

# ## Here are the implementations:

```
```cpp
// Initialize the vector to hold exactly numEntries. The vector size
// does not need to change during the lifetime of the object.
// Initialize the other members.
RingBuffer::RingBuffer(size_t numEntries, ostream* outStream)
    : m_entries { numEntries }
    , m_outStream { outStream }
    , m_wrapped { false }
{
    if (numEntries == 0) {
        throw invalid_argument { "Number of entries must be > 0." };
    }
```
```