```
```cpp
class Io_data : public Date, public Io_obj { };

void f(Io_obj* pio)
{
    Date* pd = dynamic_cast<Date*>(pio);
    // ...
}
```
```

A `dynamic_cast` to `void*` can be used to determine the address of the beginning of an object of polymorphic type. For example:

```
```cpp
void g(Ival_box* pb, Date* pd)
{
    void* pb2 = dynamic_cast<void*>(pb);    // OK
    void* pd2 = dynamic_cast<void*>(pd);    // error: Date not polymorphic
}
```
```

The object representing a base class, such as `Ival_box`, in a derived class object is not necessarily the first subobject in that object of the most derived class. So, `pb` does not necessarily hold the same address as `pb2`.

Such casts are only useful for interaction with very low-level functions (only such functions deal with `void*`s). There is no `dynamic_cast` from `void*` (because there would be no way of knowing where to find the vptr; §22.2.3).

# ### 22.2.1.1 dynamic_cast to Reference

To get polymorphic behavior, an object must be manipulated through a pointer or a reference. When a `dynamic_cast` is used for a pointer type, a `nullptr` indicates failure. That is neither feasible nor desirable for references.

Given a pointer result, we must consider the possibility that the result is `nullptr`, that is, that the pointer doesn't point to an object. Consequently, the result of a `dynamic_cast` of a pointer should always be explicitly tested. For a pointer `p`, `dynamic_cast<T*>(p)` can be seen as the question “Is the object pointed to by `p`, if any, of type `T`?” For example:

```
```cpp
void fp(Ival_box* p)
{
    if (Ival_slider* is = dynamic_cast<Ival_slider*>(p)) {    // does p point to an Ival_slider?
        // ... use is ...
    }
    else {
        // ... *p not a slider; handle alternatives ...
    }
}
```
```

On the other hand, we may legitimately assume that a reference refers to an object (§7.7.4). Consequently, `dynamic_cast<T&>(r)` of a reference is not a question but an assertion: “The object referred to by `r` is of type `T`.” The result of a `dynamic_cast` for a reference is implicitly tested by the implementation of `dynamic_cast` itself. If the operand of a `dynamic_cast` to a reference isn’t of the expected type, a `bad_cast` exception is thrown. For example: