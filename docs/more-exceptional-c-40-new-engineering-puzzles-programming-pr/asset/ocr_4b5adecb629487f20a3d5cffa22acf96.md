# Aside: Why Does C++ Do It That Way?

To understand why it's good that C++ does it this way, let's put that restriction aside for the moment and imagine that C++ did let you mention member names in constructor try block handlers. Then imagine the following case, and try to decide: Should the handler delete t_ or z_? (Again, ignore for the moment that, in real C++, it can't even refer to t_ or z_.)

```
// Example 18-1(b): Very Buggy Class
//
class X : Y
{
    T* t_;
    Z* z_;
public:
    X()
    try
    : Y(1)
    , t_( new T( static_cast<Y*>(this) ) )
    , z_( new Z( static_cast<Y*>(this), t_ ) )
    {
    /*...*/
    }
    catch(...) // Y::Y() or T::T() or Z::Z()
    { // or X::X()'s body has thrown
    // Q: should I delete t_ or z_?
    // (Note: NOT legal C++!)
    }
};
```

The first problem is that we cannot possibly know whether t_ or z_ were ever allocated. Therefore deleting either might not be safe.

Second, even if we did know that we had reached one of the allocations, we probably can't destroy *t_ or *z_ because they refer to a Y (and possibly a T) that no longer exists, and they may try to use that Y (and possibly T). Incidentally, this means that not only can't we destroy *t_ or *z_, but they can never be destroyed by anyone.

If that didn't just sober you up, it should have. I have seen people write code similar in spirit to the above, never imagining that they were creating objects that, should the wrong things happen, could never be destroyed! The good news is that there's a simple way to avoid the problem. These difficulties would largely go away if the T* members were instead held by auto_ptr or similar manager objects. (For more about the dangers of auto_ptr members and how to avoid them, turn to Items 30 and 31.)

Finally, if Y::~Y() can throw, it is not possible to reliably create an X object at any time! If you haven't been sobered yet, this should definitely do it. If Y::~Y() can throw, even writing "X x;" is fraught with peril. This reinforces the dictum that destructors must never be allowed to emit an exception under any circumstances, and writing a destructor that could emit an exception is simply an error. Destruction and emitting exceptions don't mix.