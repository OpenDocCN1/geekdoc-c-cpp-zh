# ### 33.5.2 mem_fn()

The function adaptor mem_fn(mf) produces a function object that can be called as a nonmember function. For example:

```
```cpp
void user(Shape* p)
{
    p->draw();
    auto draw = mem_fn(&Shape::draw);
    draw(p);
}
```
```

The major use of mem_fn() is when an algorithm requires an operation to be called as a nonmember function. For example:

```
```cpp
void draw_all(vector<Shape*>& v)
{
    for_each(v.begin(),v.end(),mem_fn(&Shape::draw));
}
```
```

Thus, mem_fn() can be seen as a mapping from the object-oriented calling style to the functional one.

Often, lambdas provide a simple and general alternative to binders. For example:

```
```cpp
void draw_all(vector<Shape*>& v)
{
    for_each(v.begin(),v.end(),[](Shape* p) { p->draw(); });
}
```
```

# ### 33.5.3 function

A bind() can be used directly, and it can be used to initialize an auto variable. In that, bind() resembles a lambda.

If we want to assign the result of bind() to a variable with a specific type, we can use the standard-library type function. A function is specified with a specific return type and a specific argument type.

**function<R(Argtypes...)> (§iso.20.8.11.2) (continues)**

| Code | Description |
|---|---|
| `function f {};` | f is an empty function; noexcept |
| `function f {nullptr};` | f is an empty function; noexcept |
| `function f {g};` | f is a function holding g; g can be anything that can be invoked with f's argument types |
| `function f {allocator_arg, a};` | f is an empty function; use allocator a; noexcept |
| `function f {allocator_arg, a, nullptr};` | f is an empty function; use allocator a; noexcept |
| `function f {allocator_arg, a, g};` | f is a function holding g; use allocator a; noexcept |
| `f2=f` | f2 is a copy of f |
| `f=nullptr` | f becomes empty |