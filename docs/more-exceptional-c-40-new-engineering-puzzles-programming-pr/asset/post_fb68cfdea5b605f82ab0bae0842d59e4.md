
```
{ copy( other.buf_, other.buf_ + used_, buf_ ); }
```

I've chosen to implement an additional Reserve() helper function for code clarity because it will be needed by other mutators besides Append(). Reserve() ensures that our internal buffer is at least n bytes long, and allocates additional space using an exponential-growth strategy:

```
void String::Reserve( size_t n )
{
if( len_ < n )
{
size_t newlen = max( len_ * 1.5, n );
char* newbuf = new char[ newlen ];
copy( buf_, buf_ + used_, newbuf );
delete[] buf_; // now all the real work is
buf_ = newbuf; // done, so take ownership
len_ = newlen;
}
}
```

Finally, Append() just makes sure there's enough space, then tacks on the new character:

```
void String::Append( char c )
{
Reserve( used_ + 1 );
buf_[used_++] = c;
}
```

## Aside: What's the Best Buffer Growth Strategy?

When a String object runs out of room in its currently allocated buffer, it needs to allocate a larger one. The key question is: How big should the new buffer be? Note that the question is important because the analysis we're about to do holds for other structures and containers that use allocated buffers, such as a standard vector.

There are several popular buffer growth strategies. I'll note each strategy's complexity in terms of the number of allocations required, and the average number of times a given character must be copied, for a string of eventual length N.

### a) Exact growth.

In this strategy, the new buffer is made exactly as large as required by the current operation. For example, appending one character and then appending another will force two allocations. First, a new buffer is allocated, with space for the existing string and the first new character. Next, another new buffer is allocated, with space for that and the second new character.

- Advantage: no wasted space.
- Disadvantage: poor performance. This strategy requires O(N) allocations and an average of O(N) copy operations per char, but with a high constant factor in the worst case (same as option (b) below with an increment size of 1). Control of the constant factor is in the hands of the user code, not controlled by the String implementer.

### b) Fixed-increment growth.

The new buffer should be a fixed amount larger than the current buffer. For example, a 64-byte increment size would mean that all string buffers would be an integer multiple of 64 bytes long.

- Advantage: little wasted space. The amount of unused space in the buffer is bounded by the increment size, and does not vary with the length of the string.
- Disadvantage: moderate performance. This strategy requires both O(N) allocations and an average of O(N) copy operations per char. That is, both the number of allocations and the average number of times a given char is copied vary linearly with the length of the string. However, control of the constant factor is in the hands of the String implementer.

### Exponential growth.

The new buffer is a factor of F larger than the current buffer. For example, with F = 5, appending another character to a full string that is already 100 bytes long will allocate a new buffer of length 150 bytes.

Advantage: good performance. This strategy requires O(logN) allocations and an average of O(1) copy operations per char. That is, the number of allocations varies as the log of the length of the string, but the average number of times a given char is copied is constant, which means that the amount of copying work to create a string using this strategy is at most a constant factor greater than the amount of work that would have been required had the size of the string been known in advance.

Disadvantage: some wasted space. The amount of unused space in the buffer will always be strictly less than N×F bytes, but that's still O(N) average space wastage.

The following chart summarizes the trade-offs:

| Growth Strategy | Allocations | Char Copies | Wasted Space |
|---|---|---|---|
| Exact | O(N) with high const. | O(N) with high const. | none |
| Fixed-increment | O(N) | O(N) | O(1) |
| Exponential | O(logN) | O(1) | O(N) |

In general, the best-performing strategy is exponential growth. Consider a string that starts empty and grows to 1,200 characters long. Fixed-increment growth requires O(N) allocations and, on average, requires copying each character O(N) times (in this case, using 32-byte increments, that's 38 allocations and, on average, 19 copies of each character). Exponential growth requires O(log N) allocations and, on average, requires making only O(1)—one or two—copies of each character (yes, really; see the reference below). In this case, using a factor of 1.5, that's 10 allocations and on average 2 copies of each character.

| | 1,200-char string | | 12,000-char string | |
|---|---|---|---|---|
| | Fixed-incr growth (32 bytes) | Exponential growth (1.5x) | Fixed-incr growth (32 bytes) | Exponential growth (1.5x) |
| # of memory allocations | 38 | 10 | 380 | 16 |
| avg # of copies made of each char | 19 | 2 | 190 | 2 |

This result can be surprising. For more information, see Andrew Koenig's column in the September 1998 issue of JOOP (Journal of Object-Oriented Programming). Koenig also shows why, again in general, the best growth factor is not 2 but probably about 1.5. He also shows why the average number of times a given character is copied is constant—that is, it doesn't depend on the length of the string.

## Item 14: LAZY OPTIMIZATION, PART 2: INTRODUCING LAZINESS
DIFFICULTY: 3

Copy-on-write is a common optimization. Do you know how to implement it?

Original::String (from Item 13) is all very well, but sometimes copies of string objects are taken, used without modification, and then discarded.

> "It seems a shame," the implementer of Original::String from Item 13 might frown to himself, "that I always do all the work of allocating a new buffer (which can be expensive) when it may turn out that I never need to if all the user does is read from the new string and then destroy it. I could have simply let the two string objects share a buffer under the covers, avoiding the copy for a while, and only really take a copy when I know I need to because one of the objects is going to try to modify the string. That way, if the user never modifies the copy, I never need to do the extra work!"

With a smile on her face and determination in her eyes, the implementer designs an Optimized::String that uses a copy-on-write implementation (also called "lazy copy"), implemented by reference-counting the underlying string representations:

```cpp
namespace Optimized
{
    class StringBuf
    {
    public:
        StringBuf();        // start off empty
        ~StringBuf();       // delete the buffer
        void Reserve( size_t n ); // ensure len >= n

        char*  buf;         // allocated buffer
        size_t len;         // length of buffer
        size_t used;        // # chars actually used
        unsigned refs;      // reference count

    private:
        // No copying...
        // ...
        StringBuf( const StringBuf& );
        StringBuf& operator=( const StringBuf& );
    };

    class String
    {
    public:
        String();           // start off empty
        ~String();          // decrement reference count
                            // (delete buffer if refs==0)
        String( const String& );  // point at same buffer and
                            // increment reference count
        void Append( char );      // append one character

        // ... operator=() etc. omitted ...

    private:
        StringBuf* data_;
    };
};
```

Your assignment: Implement Optimized::StringBuf and Optimized::String. You may want to add a private String::AboutToModify() helper function to simplify the logic.

- 1. This Item incidentally illustrates another use for namespaces—namely clearer exposition. It makes code easy and natural both to read as code and to talk about in human language. Writing the above description was much nicer than writing about differently named Original String and OptimizedString classes, never mind that those longer names would have made reading and writing the example code a little harder. Using namespaces judiciously can likewise improve readability in your production code and "talkability" during design meetings and code reviews.
