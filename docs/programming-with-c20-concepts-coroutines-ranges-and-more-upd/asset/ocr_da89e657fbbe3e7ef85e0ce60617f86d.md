behind them can be the same. For our String class, for example, two different pointers can still point to two strings, each containing the value “Franziska”, and by that, would be considered equal.

The member-wise comparison goes through the member variables in declaration order from top to bottom.

This is precisely the same behavior as for the special member functions. For our String class, it implies that there is a little more work to do.

This is how the final version looks:

```
```cpp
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
        return Compare(*this, other); // A We already had this
    }

    bool operator==(const String& other) const
    {
        if(mLen != other.mLen) { return false; } // B We already had this

        return Compare(*this, other) == 0; // C Compare does the work
    }

private:
    const char* mData;
    const size_t mLen;

    static std::weak_ordering
```
```