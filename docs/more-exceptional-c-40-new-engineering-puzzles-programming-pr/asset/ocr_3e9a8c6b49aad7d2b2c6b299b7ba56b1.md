Both BaseA and BaseB are clearly intended to be used as base classes but they are otherwise unrelated. Their ReadBuf() functions are intended to do different things, and the classes come from different library vendors.

Demonstrate how to write a class Derived, publicly derived from both BaseA and BaseB, which overrides both ReadBuf() independently to do different things.

The problem becomes clear when you have to write a class that inherits from both BaseA and BaseB, perhaps because you need an object that can be used polymorphically by functions in both vendors’ libraries. Here’s a naive attempt at such a function:

```
```cpp
// Example 26-1: Attempt #1, doesn't work
class Derived : public BaseA, public BaseB
{
    // ...
    int ReadBuf(const char *);
    // overrides both BaseA::ReadBuf()
    // and BaseB::ReadBuf()
};
```
```

Here Derived::ReadBuf() overrides both BaseA::ReadBuf() and BaseB::ReadBuf(). To see why that isn’t good enough given our criteria, consider the following code:

```
```cpp
// Example 26-2(a): Counterexample,
// why attempt #1 doesn't work
//
Derived d;
BaseA* pba = d;
BaseB* pbb = d;
pba->ReadBuf( "sample buffer" );
// calls Derived::ReadBuf
pbb->ReadBuf( "sample buffer" );
// calls Derived::ReadBuf
```
```

Do you see the problem? ReadBuf() is virtual in both interfaces, and it operates polymorphically just as we expect. But the same function, Derived::ReadBuf(), is invoked regardless of which interface is used. Yet BaseA::ReadBuf() and BaseB::ReadBuf() have different semantics and are supposed to do different things, not the same thing. Further, Derived::ReadBuf() has no way to tell whether it’s being called through the BaseA interface or the BaseB interface (if either), so we can’t put an “if” inside Derived::ReadBuf() to make it do something different depending on how it’s called. That’s lousy, but we’re stuck with it.

“Oh, come on,” you may be thinking. “This is an awfully contrived example, isn’t it?” Actually, it’s not. For example, John Kollins of Microsoft reports that creating a class derived from both the IObject and IConnectionPoint COM interfaces (think of these as abstract base classes composed entirely of public virtual functions) becomes problematic, because (a) both interfaces have a member function declared as virtual HRESULT Unadvise(unsigned long); and (b) typically you have to override each Unadvise() to do different things.