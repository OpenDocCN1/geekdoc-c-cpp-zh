
## examples of new expressions:

```cpp
int* ip1 = new int;
int* ip2 = new int(42);
std::vector<int>* vp1 = new std::vector<int>(100, 42);
int* aip1 = new int[256];
std::string* asp = new std::string[64];
int* aip2 = new (std::nothrow) int[10000];
alignas(std::string) char buf[sizeof(std::string)];
std::string* sp = new (static_cast<void*>(&buf))
std::string("Hello");
```

## evaluating new expression performs following:

- 1. invokes allocation function to obtain address in memory where new object or array of objects should be placed
- 2. invokes constructors to create objects in storage obtained from allocation function
- 3. if constructor fails (i.e., throws), any successfully constructed objects are destroyed (in reverse order from construction) and deallocation function called to free memory in which object or array was being constructed

### New Expressions and Allocation

- for non-array types, allocation function is single-object operator new (i.e., `operator new`) (discussed later), which can be overloaded
- for array types, allocation function is array operator new (i.e., `operator new[]`) (discussed later), which can be overloaded
- allocation function need not allocate memory (since placement arguments of new expression may be used to specify address at which to place new object)
- if allocation function has non-throwing exception specification, new expression returns null pointer upon failure otherwise `std::bad_alloc` exception is thrown
- for array type, requested size of memory may exceed size of actual array data (i.e., overhead to store size of array for use at deletion time)
- if new expression begins with unary `::` operator, allocation function's name looked up in global scope; otherwise, looked up in class scope if applicable and then global scope

- overload resolution for (single-object and array) operator new performed using argument list consisting of:
  - 1 amount of space requested, which has type `std::size_t`
  - 2 if type has extended alignment, type's alignment, which has type `std::align_val_t`
  - 3 if placement new expression, placement arguments
- if no matching function found, alignment removed from argument list and overload resolution performed again
- expression “new T” results in one of following calls:
  - `operator new(sizeof(T))`
  - `operator new(sizeof(T), std::align_val_t(alignof(T)))`
- expression “new (42, f) T” results in one of following calls:
  - `operator new(sizeof(T), 42, f)`
  - `operator new(sizeof(T), std::align_val_t(alignof(T)), 42, f)`

- expression "new T[7]" results in one of following calls:
  - `operator new[](sizeof(T) * 7 + x)`
  - `operator new[](sizeof(T) * 7 + x, std::align_val_t(alignof(T)))`
  where x is nonnegative implementation-dependent constant representing array allocation overhead
- expression "new (42, f) T[7]" results in one of following calls:
  - `operator new[](sizeof(T) * 7 + x, 42, f)`
  - `operator new[](sizeof(T) * 7 + x, std::align_val_t(alignof(T)), 42, f)`
  where x is nonnegative implementation-dependent constant representing array allocation overhead

## New Expressions and Deallocation

- for non-array types, deallocation function is single-object operator delete (i.e., operator delete) (to be discussed shortly)
- for array types, deallocation function is array operator delete (i.e., operator delete[]) (to be discussed shortly)
- if new expression begins with unary :: operator, deallocation function's name looked up in global scope; otherwise, looked up in class scope and then global scope

### Delete Expressions

- delete expression used to destroy object or array of objects created by new expression and deallocate associated memory
- delete expression has one of two forms:
  - `scope_prefix delete expr`
  - `scope_prefix delete [ ] expr`
- scope_prefix: optional unary :: operator which controls lookup of deallocation function
- expr: pointer to object or array previously created by new expression or null pointer
- first form (sometimes called single-object delete expression) is used to dispose of single object obtained from new expression
- second form (sometimes called array delete expression) is used to dispose of array of objects obtained from new expression
- delete expression has void type
- if expr is null pointer, evaluation of delete expression effectively does nothing (i.e., no destructors called and no deallocation function called)

## Delete Expressions (Continued 1)

- single object created by new expression must be deleted with single-object delete expression
- array created by new expression must be deleted with array delete expression
- examples of delete expressions:
```cpp
int *ip = new int(42);
delete ip;
std::vector<int> *vp = new std::vector<int>;
delete vp;
std::string* asp = new std::string[1024];
delete[] asp;
```

- examples of incorrect delete expressions:
```cpp
std::string* sp = new std::string;
delete[] sp;
// ERROR: must use single-object delete expression
std::string* asp = new std::string[1024];
delete asp;
// ERROR: must use array delete expression
```

- evaluating single-object delete expression performs following:
  - 1 if object of class type, invokes destructor
  - 2 invokes deallocation function for object
- evaluating array delete expression performs following:
  - 1 if array element of class type (with non-trivial destructor):
    - 1 determines size of array (which is typically stored just before or just after array element data)
    - 2 invokes destructor for each array element (in reverse order from construction, namely, backwards order)
  - 2 invokes deallocation function for array
- if delete expression prefixed by unary :: operator, deallocation function's name looked up only at global scope; otherwise at class scope if applicable and then global scope

- operator new (i.e., *operator new*) is operator used to determine address at which to place new object to be created
- most frequently invoked indirectly via new expression, but can be called directly
- operator new may or may not allocate memory
- operator can be overloaded as global function or (implicitly static) member function
- operator has return type `void*` and returns address at which new object to be created should be placed
- first parameter to operator always of type `std::size_t` and specifies number of bytes of storage needed for new object to be created
- several overloads of global operator new provided by language and standard library
- `std::nothrow` is dummy variable of type `const std::nothrow_t` that can be used for overload disambiguation

```cpp
void* operator new(std::size_t size);
```

- allocates size bytes of storage that is suitably aligned for any object of this size not having extended alignment
- throws std::bad_alloc exception upon failure

```cpp
void* operator new(std::size_t size,
std::align_val_t align);
```

- allocates size bytes of storage with guaranteed alignment of align
- throws std::bad_alloc exception upon failure

```cpp
void* operator new(std::size_t size,
const std::nothrow_t& tag);
```

- allocates size bytes of storage suitably aligned for any object of this size not having extended alignment
- returns null pointer upon failure

```cpp
void* operator new(std::size_t size,
std::align_val_t align, const std::nothrow_t& tag);
```

- allocates size bytes of storage with guaranteed alignment of align
- returns null pointer upon failure

```cpp
void* operator new(std::size_t size, void* ptr)
noexcept;
```

- non-allocating
- simply returns ptr, assuming ptr points to storage of at least size bytes with appropriate alignment
- cannot fail
- not useful to invoke directly, since function effectively does nothing
- intended to be invoked by non-allocating placement new expressions
