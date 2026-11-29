The standard provides:

# Assertions (§iso.7)

```
static_assert(e,s)
```

Evaluate e at compile time; give s as a compiler error message if !e assert(e)

If the macro NDEBUG is not defined, evaluate e at run time

and if !e, write a message to cerr and abort(); if NDEBUG is defined, do nothing ptg10564057

For example:

```
template<typename T>
void draw_all(vector<T*>& v)
{
static_assert(Is_base_of<Shape,T>(),"non-Shape type for draw_all()"); for (auto p : v) {
assert(p!=nullptr);
// ...
}
}
```

The assert() is a macro found in <cassert> . The error message produced by assert() is implementation-defined but should contain the source file name (__FILE__), and the source line number (__LINE__) containing the assert().