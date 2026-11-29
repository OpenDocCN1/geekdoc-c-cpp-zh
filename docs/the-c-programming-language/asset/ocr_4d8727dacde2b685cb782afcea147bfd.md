A more selective, and often better, approach is to supply these operations for a specific class. This class might be the base for many derived classes. For example, we might like to have a class **Employee** provide a specialized allocator and deallocator for itself and all of its derived classes:

```
```cpp
class Employee {
 public:
  // ...

  void* operator new(size_t);
  void operator delete(void*, size_t);

  void* operator new[](size_t);
  void operator delete[](void*, size_t);
};
```
```

Member **operator new()**s and **operator delete()**s are implicitly **static** members. Consequently, they don't have a **this** pointer and do not modify an object. They provide storage that a constructor can initialize and a destructor can clean up.

```
```cpp
void* Employee::operator new(size_t s)
{
  // allocate s bytes of memory and return a pointer to it
}

void Employee::operator delete(void* p, size_t s)
{
  if (p) {   // delete only if p!=0; see §11.2, §11.2.3
    // assume p points to s bytes of memory allocated by Employee::operator new()
    // and free that memory for reuse
  }
}
```
```

The use of the hitherto mysterious **size_t** argument now becomes obvious. It is the size of the object being **deleted**. Deleting a “plain” **Employee** gives an argument value of **sizeof(Employee)**; deleting a **Manager** derived from **Employee** that does not have its own **operator delete()** gives an argument value of **sizeof(Manager)**. This allows a class-specific allocator to avoid storing size information with each allocation. Naturally, a class-specific allocator can store such information (as a general-purpose allocator must) and ignore the **size_t** argument to **operator delete()**. However, doing so makes it harder to improve significantly on the speed and memory consumption of a general-purpose allocator.

How does a compiler know how to supply the right size to **operator delete()**? The type specified in the **delete** operation matches the type of the object being **deleted**. If we **delete** an object through a pointer to a base class, that base class must have a **virtual** destructor (§17.2.5) for the correct size to be given:

```
```cpp
Employee* p = new Manager;  // potential trouble (the exact type is lost)
// ...
delete p;                     // hope Employee has a virtual destructor
```
```

In principle, deallocation is then done by the destructor (which knows the size of its class).