| Operation | Effect |
|---|---|
| `sp.get()` | Returns the stored pointer (usually the address of the owned object or nullptr if none) |
| `*sp` `sp->...` | Returns the owned object (undefined behavior if none) Provides member access for the owned object (undefined behavior if none) |
| `sp.use_count()` | Returns the number of shared owners (including `sp`) or 0 if the shared pointer is empty |
| `sp.unique()` | Returns whether `sp` is the only owner (equivalent to `sp.use_count() == 1` but might be faster) |
| `if (sp)` | Operator `bool()`: yields whether `sp` is empty |
| `sp1 == sp2` `sp1 != sp2` `sp1 < sp2` `sp1 <= sp2` `sp1 > sp2` `sp1 >= sp2` | Calls `==` for the stored pointers (nullptr is possible) Calls `!=` for the stored pointers (nullptr is possible) Calls `<` for the stored pointers (nullptr is possible) Calls `<=` for the stored pointers (nullptr is possible) Calls `>` for the stored pointers (nullptr is possible) Calls `>=` for the stored pointers (nullptr is possible) |
| `static_pointer_cast(sp)` `dynamic_pointer_cast(sp)` `const_pointer_cast(sp)` | `dynamic_cast<>` semantic for `sp` `dynamic_cast<>` semantic for `sp` `const_cast<>` semantic for `sp` |
| `get_deleter(sp)` | Returns the address of the deleter, if any, or nullptr otherwise |
| `strm << sp` | Calls the output operator for its raw pointer (is equal to `strm << sp.get()`) |
| `sp.owner_before(sp2)` `sp.owner_before(wp)` | Provides a strict weak ordering with another shared pointer Provides a strict weak ordering with a weak pointer |

# Table 5.4. Operations of shared_ptrs, Part 2

get_deleter() yields a pointer to the function defined as a deleter, if any, or nullptr otherwise. The pointer is valid as long as a shared pointer owns that deleter. To get the deleter, however, you have to pass its type as a template argument. For example:

```
auto del = [] (int* p) {
    delete p;
};
std::shared_ptr<int> p(new int, del);
decltype(del)* pd = std::get_deleter<decltype(del)>(p);
```

Note that shared pointers do not provide a release() operation to give up ownership and return the control of an object back to the caller. The reason is that other shared pointers might still own the object.