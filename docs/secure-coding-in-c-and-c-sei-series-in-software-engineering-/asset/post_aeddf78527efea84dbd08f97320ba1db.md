
namespace scope other than global scope, and you cannot declare it as static in global scope. Allocation functions have a return type of `void *`. The first parameter is the requested size of the allocation and has type `std::size_t`. The allocation function attempts to allocate the requested amount of storage. If it is successful, it returns the address of the start of a block of storage whose length in bytes is at least as large as the requested size. There are no constraints on the contents of the allocated storage on return from the allocation function. The order, contiguity, and initial value of storage allocated by successive calls to an allocation function are unspecified. The pointer returned is suitably aligned so that it can be converted to a pointer of any complete object type with a fundamental alignment requirement and then used to access the object or array in the storage allocated (until the storage is explicitly deallocated by a call to a corresponding deallocation function). Even if the size of the space requested is zero, the request can fail. If the request succeeds, the value returned is a non-null pointer value `p0`, different from any previously returned value `p1`, unless that value `p1` was subsequently passed to an `operator delete()` function. The effect of dereferencing a pointer returned as a request for zero size is undefined. The intent is to have `operator new()` implementable by calling `std::malloc()` or `std::calloc()`, so the rules are substantially the same. C++ differs from C in requiring a zero request to return a non-null pointer.

## Allocation Failure

Typically, allocation functions that fail to allocate storage indicate failures by throwing an exception that would match an exception handler of type `std::bad_alloc`:

```
T* p1 = new T; // throws bad_alloc on failure
```

If new is called with the `std::nothrow` argument, the allocation function does not throw an exception if the allocation fails. Instead, a null pointer is returned.

```
T* p2 = new(std::nothrow) T; // returns 0 on failure
```

Exception handling allows programmers to encapsulate error-handling code for allocation, which generally provides for cleaner, clearer, and more efficient code.

Example 4.5 shows how exception handling is used in C++ to catch memory allocation failures for the throw form of the `new` operator.

## Example 4.5. Exception Handling for the new Operator

Click here to view code image

```
1 int *pn;
2 try {
3   pn = new int;
4 }
5 catch (std::bad_alloc) {
6   // handle failure from new
7 }
8
9 /* pn = 5;
/* ... */
```

When an exception is thrown, the runtime mechanism first searches for an appropriate handler in the current scope. If no such handler exists, control is transferred from the current scope to a higher block in the calling chain. This process continues until an appropriate handler is found. If no handler at any level catches the exception, the `std::terminate()` function is automatically called. By default, `terminate()` calls the standard C library function `abort()`, which abruptly exits the program.

When `abort()` is called, no calls to normal program termination functions occur, which means that destructors for global and static objects do not execute.

In C++ it is not necessary to explicitly check each allocation for a failure but instead to handle exceptions thrown in response to failures. Well-written C++ programs have many fewer handlers than invocations of the allocation functions. In contrast, well-written C programs must have as many tests for failures as there are invocations of allocation functions.

A standard idiom for handling allocation and allocation failure in C++ is **Resource Acquisition Is Initialization** (RAII). RAII is a simple technique that harnesses C++'s notion of object lifetime to control program resources such as memory, file handles, network connections, audit trails, and so forth. To keep track of a resource, create an object and associate the resource's lifetime with the object's lifetime. This allows you to use C++'s object-management facilities to manage resources. In its simplest form, an object is created whose constructor acquires a resource and whose destructor frees the resource [Dewhurst 2005].

Example 4.6 defines a simple class `intHandle` that encapsulates the memory for an object of type `int`.

## Example 4.6. Resource Acquisition Is Initialization

![](img/306ff08bf9633cc820247ee762b7c9da_110_0.png)

```
01 class intHandle {
02 public:
03 explicit intHandle(int *anInt)
04 : i_(anInt) {} // acquire resource
05 ~intHandle() {
06 delete i_; // release resource
07 }
08 intHandle &operator=(const int i) {
09 *i_ = i;
10 return *this;
11 }
12 int *get() { // access resource
13 return i_;
14 }
15 private:
16 intHandle(intHandle&) = delete;
17 void operator=(intHandle&) = delete;
18 int *i_;
19 };
20 void f(void) {
21 intHandle ih(new int);
22 ih = 5;
23 /* ... */
24 }
```

Using a standard mechanism like std::unique_ptr accomplishes the same thing but is simpler:

```
std::unique_ptr<int> ip (new int);
*ip = 5;
```

The std::bad_array_new_length exception is thrown by the new expression to report invalid array lengths if the

- Array length is negative
- Total size of the new array would exceed implementation-defined maximum value
- Number of initializer clauses in a braced-init-list exceeds the number of elements to initialize

Only the first array dimension may generate this exception; dimensions other than the first are constant expressions and are checked at compile time.

The std::bad_array_new_length exception is derived from std::bad_alloc. Example 4.7 shows the three conditions under which std::bad_array_new_length should be thrown.

## Example 4.7. When std::bad_array_new_length Should Be Thrown

![](img/306ff08bf9633cc820247ee762b7c9da_110_1.png)

```
01 #include <iostream>
02 #include <new>
03 #include <climits>
04 
05 int main(void) {
06 int negative = -1;
07 int small = 1;
08 int large = INT_MAX;
09 try {
10 new int[negative]; // negative size
11 } catch(const std::bad_array_new_length &e) {
12 std::cout << e.what() << '\n';
13 }
14 try {
15 new int[small]{1, 2, 3}; // too many initializers
16 } catch(const std::bad_array_new_length &e) {
17 std::cout << e.what() << '\n';
18 }
19 try {
20 new int[large]{1000000}; // too large
21 } catch(const std::bad_array_new_length &e) {
22 std::cout << e.what() << '\n';
23 }
```

C++ allows a callback, a new handler, to be set with `std::set_new_handler()`. The new handler must be of the standard type `new_handler`:

```
typedef void (*new_handler)();
```

An allocation function that fails to allocate storage can invoke the currently installed handler function, if any. If the new handler returns, the allocation function retries the allocation.

One action the handler can do is make more memory available. For example, explicitly freeing data structures or running a garbage collector will free memory and allow the allocation function to succeed on the next iteration. Other actions available to the handler include throwing an exception, going to different handlers, or terminating the program. If none of these actions are taken, an infinite loop between the allocation function and the handler is possible.

A program-supplied allocation function can obtain the address of the currently installed handler function using the `std::get_new_handler()` function. The following is an example of a function that sets a new handler function, allocates storage, and then restores the original handler function:

Click here to view code image

```
1 extern void myNewHandler();
2 void someFunc() {
3   std::new_handler origHandler =
4     std::set_new_handler(myNewHandler);
5   // allocate some memory...
6   // restore previous new handler
7   std::set_new_handler(origHandler);
8 }
```

## Deallocation Functions

Deallocation functions are class member functions or global functions; it is incorrect to declare a deallocation function in a namespace scope other than global scope or static in global scope.

Each deallocation function returns `void`, and its first parameter is `void *`. A deallocation function can have more than one parameter. If a class `T` has a member deallocation function named `operator delete()` with exactly one parameter, then that function is a usual (nonplacement) deallocation function. If class `T` does not declare such an `operator delete()` function but does declare a member deallocation function `operator delete()` with exactly two parameters, the second of which has type `std::size_t`, then this function is a usual deallocation function. The same is true for the `operator delete[]()` function. The usual deallocation functions have the following signatures:

Click here to view code image

```
void operator delete(void *);
void operator delete(void *, size_t);
void operator delete[](void *);
void operator delete[](void *, size_t);
```

For the two-argument form of these functions, the first argument is a pointer to the memory block to deallocate, and the second argument is the number of bytes to deallocate. This form might be used from a base class to delete an object of a derived class.

The value of the first argument supplied to a deallocation function may be a null pointer value; if so, and if the deallocation function is supplied by the standard library, the call has no effect.

If the argument given to a deallocation function in the standard library is a pointer that is not the null pointer value, the deallocation function deallocates the storage referenced by the pointer, rendering invalid all pointers referring to any part of the deallocated storage. The effect of using an invalid pointer value (including passing it to a deallocation function) is undefined. On some implementations, it causes a system-generated runtime fault; on other systems, an exploitable vulnerability.

## Garbage Collection

Garbage collection (automatic recycling of unreferenced regions of memory) is optional in C++; that is, a garbage collector (GC) is not required.

The Boehm-Demers-Weiser conservative garbage collector can be used as a garbage-collecting replacement for C or C++ memory managers. It allows you to allocate memory as you normally would without explicitly deallocating memory that is no longer useful. The collector automatically recycles the memory associated with unreachable objects (that is, objects that can no longer be otherwise accessed). Alternatively, the garbage collector may be used as a leak detector for C or C++ programs,
