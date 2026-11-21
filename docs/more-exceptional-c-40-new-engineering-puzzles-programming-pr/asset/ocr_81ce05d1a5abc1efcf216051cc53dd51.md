So here's one way we can do it:

```
// Example 4-2(c): Better, requires
// exactly T* T::Clone() const
// T must provide T* T::Clone() const
template<typename T>
class C
{
public:
    // in C's destructor (easier than putting it
    // in every C constructor):
    //-C()
    {
        T* (T::*test)() const = T::&::Clone;
        // ...
        // suppress warnings about unused variables
        // this unused variable is likely to be optimized
        // away entirely
    }
    // ...
};
// ...
```

Or, a little more cleanly and extensibly:

```
// Example 4-2(d): Alternative way of requiring
// exactly T* T::Clone() const
// T must provide T* T::Clone() const
template<typename T>
class C
{
    bool ValidateRequirements() const
    {
        T* (T::*test)() const = T::&::Clone;
        // ...
        // suppress warnings about unused variables
        return true;
    }

public:
    // in C's destructor (easier than putting it
    // in every C constructor):
    //-C()
    {
        assert( ValidateRequirements() );
    }

    // ...
};
```