operations on such objects. We access members using the object.member notation. For example:

```
X var;               // var is a variable of type X
var.m = 7;           // assign to var's data member m
int x = var.mf(9);   // call var's member function mf()
```

You can read var.m as var's m. Most people pronounce it "var dot m" or "var's m." The type of a member determines what operations we can do on it. We can read and write an int member, call a function member, etc.

A member function, such as X's mf(), does not need to use the var.m notation. It can use the plain member name (m in this example). Within a member function, a member name refers to the member of that name in the object for which the member function was called. Thus, in the call var.mf(9), the m in the definition of mf() refers to var.m.

# 9.3 Interface and implementation

Usually, we think of a class as having an interface plus an implementation. The interface is the part of the class's declaration that its users access directly. The implementation is that part of the class's declaration that its users access only indirectly through the interface. The public interface is identified by the label public: and the implementation by the label private:. You can think of a class declaration like this:

```
class X {        // this class's name is X
public:
    // public members:
    //     – the interface to users (accessible by all)
    //     functions
    //     types
    //     data (often best kept private)
private:
    // private members:
    //     – the implementation details (used by members of this class only)
    //     functions
    //     types
    //     data
};
```

Class members are private by default; that is,