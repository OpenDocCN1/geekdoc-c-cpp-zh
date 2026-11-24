# 6.3.1 Member-wise comparison with =default

The truth is, we are not done yet. Requesting the default spaceship or equality-operators will lead to a member-wise comparison done by the compiler for us. Our String class contains a pointer, which during a member-wise comparison is not deep-compared. Just the two pointer addresses are. It depends on your application whether this is the right thing. For example, in a scenario where the data behind a pointer is not relevant, only the address of the pointer ==default can be enough. A memory management class like shared_ptr is an example. When comparing two shared_ptr, it is enough to know that the two pointers are different, to know that we are looking at two separate allocations. Whether the data of these two pointers is the same is a different question.

Whenever the data to which the pointer refers to should be compared, =default is the wrong solution. In such a case, two pointer addresses can be different, but the data behind them can be the same. For our String class, for example, two different pointers can still point to two strings, each containing the value “Franziska”, and by that, would be considered equal.

Member-wise comparison goes through the member variables in declaration order from top to bottom.

This is exactly the same behavior as for the special member functions. For our String class, it implies that there is a little more work to do.

This is how the final version looks:

```
class String {
public:
    template<size_t N>
    explicit String(const char (&src)[N])
        : mData(src)
        , mLen(N)
    {}

    const char* begin() const { return mData; }
    const char* end() const { return mData + mLen; }

    auto operator<=>(const String& other) const
    {
```