```
```cpp
mEntries[mNext++] = entry;
// Check if we've reached the end of the buffer. If so, we need to wrap.
if (mNext >= mNumEntries) {
    mNext = 0;
    mWrapped = true;
}
// If there is a valid ostream, write this entry to it.
if (mOstr != nullptr) {
    *mOstr << entry << endl;
}
}
ostream* RingBuffer::setOutput(ostream* newOstr)
{
    ostream* ret = mOstr;
    mOstr = newOstr;
    return ret;
}
// operator<< uses an ostream_iterator to "copy" entries directly
// from the vector to the output stream.
// operator<< must print the entries in order. If the buffer has wrapped,
// the earliest entry is one past the most recent entry, which is the entry
// indicated by mNext. So first print from entry mNext to the end.
// Then (even if the buffer hasn't wrapped) print from the beginning to mNext-1.
ostream& operator<<(ostream& ostr, const RingBuffer& rb)
{
    if (rb.mWrapped) {
        // If the buffer has wrapped, print the elements from
        // the earliest entry to the end.
        copy(rb.mEntries.begin() + rb.mNext, rb.mEntries.end(),
             ostream_iterator<string>(ostr, "\n"));
    }
    // Now, print up to the most recent entry.
    // Go up to begin() + mNext because the range is not inclusive on the
    // right side.
    copy(rb.mEntries.begin(), rb.mEntries.begin() + rb.mNext,
         ostream_iterator<string>(ostr, "\n"));
    return ostr;
}
```
```

Code snippet from RingBuffer/RingBuffer.cpp

# # Using the Ring Buffer

In order to use the ring buffer, you can declare an object and start adding messages to it. When you want to print the buffer, just use operator<< to print it to the appropriate ostream. Here is the earlier start-time debug mode program modified to show use of a ring buffer instead:

![](bbox=[0.1, 0.87, 0.18, 0.93])

```
```cpp
RingBuffer debugBuf;
class ComplicatedClass
{
    public:
```
```