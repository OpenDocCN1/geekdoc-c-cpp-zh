# 2. Demonstrate how to make Optimized::String thread-safe:

+   a) assuming that there are atomic operations to get, set, and compare integer values; and

+   b) assuming that there aren't.

I'm going to answer (b) first because it's more general. What's needed here is a lock-management device such as a mutex.4 The key to what we're about to do is quite simple. It turns out that if we do things right, we need only lock access to the reference count itself.

Before doing anything else, we need to add a Mutex member object into Optimized::StringBuf. Let's call the member m:

```
namespace Optimized
{
class StringBuf
{
public:
StringBuf(); // start off empty
~StringBuf(); // delete the buffer
StringBuf( const StringBuf& other, size_t n = 0 ); // initialize to copy of other,
// and ensure len >= n

void Reserve( size_t n ); // allocate len >= n

char* buf; // allocated buffer
size_t len; // length of buffer
size_t used; // # chars actually used
unsigned refs; // reference count
Mutex m; // serialize work on this object

private:
// No copying..
// StringBuf( const StringBuf& );
StringBuf& operator=( const StringBuf& );
};
};
```

The only function that necessarily operates on two StringBuf objects at once is the copy constructor. String only calls StringBuf's copy constructor from two places (from String's own copy constructor and from AboutToModify()). Note that String only needs to serialize access to the reference count, because by definition no String will do any work on a StringBuf that's shared. (If it is shared, it will be read

+   4. If you're using Win32, what's called a "critical section" (a slight hijacking of the term) is a lot more efficient than a mutex, and should be used unless you really need the Win32 mutex's heavyweight facilities.