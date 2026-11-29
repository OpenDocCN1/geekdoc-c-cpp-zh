So, on a system with virtual memory, this program can consume a lot of disk space and take a long time doing so before the exception is thrown.

We can specify what `new` should do upon memory exhaustion; see §30.4.1.3.

In addition to the functions defined in `<new>`, a user can define `operator new()`, etc., for a specific class (§19.2.5). Class members `operator new()`, etc., are found and used in preference to the ones from `<new>` according to the usual scope rules.

# ## 11.2.4 Overloading new

By default, operator `new` creates its object on the free store. What if we wanted the object allocated elsewhere? Consider a simple class:

```
```cpp
class X {
public:
X(int);
// ...
};
```
```

We can place objects anywhere by providing an allocator function (§11.2.2.3) with extra arguments and then supplying such extra arguments when using `new`:

```
```cpp
void* operator new(size_t, void* p) { return p; }
// explicit placement operator
```
```