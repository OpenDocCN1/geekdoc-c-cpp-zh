```
```cpp
public:
File_ptr(const char* n, const char* a) // open file n
: p{fopen(n,a)}
{
if (p==nullptr) throw runtime_error{"File_ptr: Can't open file"};
}

File_ptr(const string& n, const char* a) // open file n
:File_ptr{n.c_str(),a}
{ }

explicit File_ptr(FILE* pp) // assume ownership of pp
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

We can construct a File_ptr given either a FILE* or the arguments required for fopen(). In either case, a File_ptr will be destroyed at the end of its scope and its destructor will close the file. File_ptr ptg10564057