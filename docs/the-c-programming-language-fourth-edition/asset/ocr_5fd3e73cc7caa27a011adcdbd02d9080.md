In low-level code, we occasionally need to store or pass along an address of a memory location without actually knowing what type of object is stored there. A void* is used for that. You can read void* as “pointer to an object of unknown type.”

# Section 7.2.1

# void*

173

A pointer to any type of object can be assigned to a variable of type void*, but a pointer to function (§12.5) or a pointer to member (§20.6) cannot. In addition, a void* can be assigned to another void*, void*s can be compared for equality and inequality, and a void* can be explicitly converted to another type. Other operations would be unsafe because the compiler cannot know what kind of object is really pointed to. Consequently, other operations result in compile-time errors. To use a void*, we must explicitly convert it to a pointer to a specific type. For example: void f(int* pi)

```
{
void* pv = pi; // ok: implicit conversion of int* to void*
*pv; // error : can’t dereference void*
++pv; // error : can’t increment void* (the size of the object pointed to is
unknown) int* pi2 = static_cast<int*>(pv); // explicit conversion back to
int*
double* pd1 = pv;
// error
double* pd2 = pi;
// error
```