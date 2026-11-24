A lot of code for such a simple task, and we are still in UB-land! What works in C and depending on the optimization level is not allowed in C++. In C++, we are only allowed to read the active member of a union. So, in our case, we can only read back f, but not i.

This leaves us with something that looks like a non-option, using memcpy and copying the float into the int, as shown in 2. This actually works reliably and is well-defined behavior. It’s just that the code doesn’t look all that appealing. A search on the internet reveals that others have had that situation as well, and have written a function template wrapper around that memcpy called bit_cast. Of course, bit_cast then does a couple of additional checks, such as to ensure that source and destination have the same size.

In C++20, there is no need to implement bit_cast ourselves, as the standard now comes with that type in header <bit>:

```
const float pi = 3.14f;
const uint32_t pii = std::bit_cast<uint32_t>(pi);
```

Aside from the fact that we do not need to implement and maintain bit_cast, this new type ensures that various checks are performed to ensure that the conversion is valid. The two types not only need to have the same size, they also need to be trivially copyable. What remains the same is that bit_cast doesn’t do any kind of rounding. In the example, the .14 are cut off, only the 3 ends up in pii.

For all those who have a lot of constexpr code, the good news is that the STL bit_cast is constexpr. should the two types and their subobjects have:

+   - no union
+   - no a pointer or member-pointer
+   - no volatile
+   - no non-static data members that are references

C++20 enables us for the first time to have a standardized way of casting the bit-values of one type to another, and if the types satisfy the requirements above, bit_cast is also constexpr.