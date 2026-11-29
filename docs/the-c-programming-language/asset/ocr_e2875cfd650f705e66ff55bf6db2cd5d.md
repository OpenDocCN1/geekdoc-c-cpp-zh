strongly resembles the behavior of local objects created by constructors and destroyed by destructors. Thus, we can handle such resource acquisition and release problems using objects of classes with constructors and destructors. For example, we can define a class `File_ptr` that acts like a `FILE*`:

```
```cpp
class File_ptr {
    FILE* p;
public:
    File_ptr(const char* n, const char* a)        // open file n
        :p{fopen(n,a)}
    {
        if (p==nullptr) throw runtime_error("File_ptr: Can't open file");
    }

    File_ptr(const string& n, const char* a)      // open file n
        :File_ptr(n.c_str(),a)
    { }

    explicit File_ptr(FILE* pp)                   // assume ownership of pp
        :p{pp}
    {
        if (p==nullptr) throw runtime_error("File_ptr: nullptr");
    }

    // ... suitable move and copy operations ...

    ~File_ptr() { fclose(p); }

    operator FILE*() { return p; }
};
```
```

We can construct a `File_ptr` given either a `FILE*` or the arguments required for `fopen()`. In either case, a `File_ptr` will be destroyed at the end of its scope and its destructor will close the file. `File_ptr` throws an exception if it cannot open a file because otherwise every operation on the file handle would have to test for `nullptr`. Our function now shrinks to this minimum:

```
```cpp
void use_file(const char* fn)
{
    File_ptr f(fn,"r");
    // ... use f ...
}
```
```

The destructor will be called independently of whether the function is exited normally or exited because an exception is thrown. That is, the exception-handling mechanisms enable us to remove the error-handling code from the main algorithm. The resulting code is simpler and less error-prone than its traditional counterpart.

This technique for managing resources using local objects is usually referred to as “Resource Acquisition Is Initialization” (RAII; §5.2). This is a general technique that relies on the properties of constructors and destructors and their interaction with exception handling.