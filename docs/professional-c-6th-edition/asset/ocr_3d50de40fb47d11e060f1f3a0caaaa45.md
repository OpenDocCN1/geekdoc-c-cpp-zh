> NOTE Customizing and extending the Standard Library is rarely necessary. If you're happy with the existing Standard Library containers and algorithms, you can skip this chapter. However, if you really want to understand the Standard Library, not just use it, give this chapter a chance. You should be comfortable with the operator-overloading material from Chapter 15, "Overloading C++ Operators," and because this chapter uses templates extensively, you should also be comfortable with the template material from Chapter 12, "Writing Generic Code with Templates," before continuing.

# ALLOCATORS

Every Standard Library container takes an Allocator type as a template type parameter, for which the default usually suffices. For example, the vector template definition looks like this:

```
template <class T, class Allocator = allocator<T>> class vector;
```

The container constructors then allow you to pass in an object of type Allocator. This permits you to customize the way the containers allocate memory. Every memory allocation performed by a container is made with a call to the allocate() member function of the Allocator object. Conversely, every deallocation is performed with a call to the deallocate() member function of the Allocator object. When a Standard Library container takes an Allocator parameter, that parameter always defaults to std::allocator<T> if not provided. The allocate() and deallocate() member functions of std::allocator<T> are simple wrappers around new and delete.

Keep in mind that allocate() simply allocates a big-enough block of uninitialized memory and does not call any object constructor. Similarly, deallocate() simply frees the memory block and does not call any destructor. Once a memory block has been allocated, a placement new operator (see Chapter 15) can be used to construct an object in place. The following code snippet shows a contrived example. Chapter 29, "Writing Efficient C++," shows a more realistic use of an allocator for the implementation of an object pool.

```
class MyClass {};
int main()
{
   // Create an allocator to use.
   std::allocator<MyClass> alloc;
   // Allocate an uninitialized memory block for 1 instance of MyClass.
   auto* memory { alloc.allocate(1) };

   // Use placement new operator to construct a MyClass in place.
   ::new (memory) MyClass {};

   // Destroy MyClass instance.
   std::destroy_at(memory);

   // Deallocate memory block.
   alloc.deallocate(memory, 1);
   memory = nullptr;
}
```