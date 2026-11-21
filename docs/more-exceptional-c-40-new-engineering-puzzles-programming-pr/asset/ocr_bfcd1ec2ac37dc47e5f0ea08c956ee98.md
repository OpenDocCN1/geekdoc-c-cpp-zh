We can express this by turning f() into a class, as demonstrated in Example 33-3(e), except whereas in Example 33-3(e) the class was at global scope, it is now a nested class and accessed via a passthrough helper function.

```
// Example 33-4(a): The complete and nicely
// extensible solution, now applied to a
// member function
//
class C
{
    int data_;
    friend class C_f;
public:
    int f( int i );
};

class C_f
{
    C* self;
    int retval;
    int g( int i ) { return self->data_ + i; }

public:
    C_f( C* c, int i ) : self( c )
    {
        retval = g( self->data_ + i*2 );
    }

    operator int() const { return retval; }
};

int c::f( int i ) { return C_f( this, i ); }
```

# Summary

This approach illustrated above in Examples 33-3(e) and 33-4(a) simulates most of the features of local functions and is easily extensible to any number of local functions. Its main weakness is that it requires that all variables be defined at the start of the “function” and doesn’t (easily) allow us to declare variables closer to point of first use. It’s also more tedious to write than a local function would be, and it is clearly a workaround for a language limitation. But, in the end, it’s not bad, and it demonstrates some of the power inherent in function objects over plain functions.

The purpose of this Item wasn’t just to learn about how nice it might be to have local functions in C++. The purpose was, as always, to set a specific design problem, explore alternative methods for solving it, and weigh the solutions to pick the best-engineered option. Along the way, we also got to experiment with various C++ features and see through use what makes function objects useful.