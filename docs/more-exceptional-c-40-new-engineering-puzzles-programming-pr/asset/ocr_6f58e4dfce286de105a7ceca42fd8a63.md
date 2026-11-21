```
{
public:
    FlagNthImpl( size_t n ) : i(0), n(n) { }
    size_t i;
    const size_t n;
};

class FlagNth
{
public:
    FlagNth( size_t n )
        : pimpl_( new FlagNthImpl( n ) )
    {
    }
}

template <typename T>
bool operator()( const T& )
{
    return ++(pimpl_->i) == pimpl_->n;
}

private:
    CountedPtr<FlagNthImpl> pimpl_;
};
```

But this doesn't, and can't, solve the ordering problem (b) above. That is, you, the programmer, are entirely dependent on the order in which the predicate is applied by the algorithm. There's no way around this, not even with fancy pointer techniques, unless the algorithm itself guarantees a traversal order.

# **Follow-Up Question**

The follow-up question, above, was to provide a suitable implementation of Counted Ptr, a smart pointer for which making a new copy just points at the same representation, and the last copy to be destroyed cleans up the allocated object. Here is one that works, although it could be beefed up further for production use:

```
template <typename T>
class CountedPtr
{
private:
    class Impl
    {
    public:
        Impl( T* pp ) : p( pp ), refs( 1 ) { }

        ~Impl() { delete p; }

        T* p;
        size_t refs;
    };

    Impl* impl_;
```