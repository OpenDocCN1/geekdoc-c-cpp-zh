If this definition were not supplied, you could still derive other classes from B, but they could never be instantiated, which makes them not particularly useful.

**Guideline**
Always make base class destructors virtual and public or nonvirtual and protected.

# ## 2. Force Conscious Acceptance of Default Behavior

If a derived class doesn't choose to override a normal virtual function, it just inherits the base version's behavior by default. If you want to provide a default behavior but not let derived classes just inherit it "silently" like this, you can make it pure virtual and still provide a default the derived class author has to call deliberately if he wants it.

```
```cpp
// Example 27-2(b)
//
class B
{
protected:
    virtual bool f() = 0;
};

bool B::f()
{
    return true; // this is a good default, but
                 // shouldn't be used blindly
}

class D : public B
{
    bool f()
    {
        return B::f(); // if D wants the default
                       // behaviour, it has to say so
    }
};
```
```

In the "gang of four" book Design Patterns [Gamma95], the State pattern demonstrates one example of how this technique can be put to good use.

# ## 3. Provide Partial Behavior

It's often useful to provide partial behavior to a derived class which the derived class must still complete. The idea is that the derived class executes the base class's implementation as part of its own implementation: