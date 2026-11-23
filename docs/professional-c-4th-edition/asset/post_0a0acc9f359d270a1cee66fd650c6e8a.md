

```cpp
cout << "Before: i = " << i << ", b = " << b << endl;
tie(i, std::ignore, b) = t1;
cout << "After: i = " << i << ", b = " << b << endl;
```

```
Before: i = 0, b = 0
After: i = 16, b = 1
```

## Concatenation

You can use std::tuple_cat() to concatenate two tuples into one tuple. In the following example, the type of t3 is tuple<int, string, bool, double, string>:

```cpp
tuple<int, string, bool> t1(16, "Test", true);
tuple<double, string> t2(3.14, "String 2");
auto t3 = tuple_cat(t1, t2);
```

## Comparisons

Tuples also support the following comparison operators: ==, !=, <, >, <=, and >=. For the comparison operators to work, the element types stored in the tuple should support them as well. Here is an example:

```cpp
tuple<int, string> t1(123, "def");
tuple<int, string> t2(123, "abc");
if (t1 < t2) {
    cout << "t1 < t2" << endl;
} else {
    cout << "t1 > t2" << endl;
}
```

The output is as follows:

```
t1 > t2
```

Tuple comparisons can be used to easily implement lexicographical comparison operators for custom types that have several data members. For example, suppose you have a simple structure with three data members:

```cpp
struct Foo
{
    int mInt;
    string mStr;
    bool mBool;
};
```

*Of course, in production-quality code, you should have private data members with public getters and possibly public setters. A public struct is used in this example to keep the code compact and to the point.

Implementing a correct operator< for Foo is not trivial! However, using `std::tie()` and tuple comparisons, this becomes a simple one-liner:

```cpp
bool operator<(const Foo& f1, const Foo& f2)
{
    return tie(f1.mInt, f1.mStr, f1.mBool) <
           tie(f2.mInt, f2.mStr, f2.mBool);
}
```

Here is an example of its use:

```cpp
Foo f1{ 42, "Hello", 0 };
Foo f2{ 32, "World", 0 };
cout << (f1 < f2) << endl;
cout << (f2 < f1) << endl;
```

## make_from_tuple

`std::make_from_tuple()` constructs an object of a given type `T`, passing the elements of a given tuple as arguments to the constructor of `T`. For example, suppose you have the following class:

```cpp
class Foo
{
public:
    Foo(string str, int i) : mStr(str), mInt(i) {}
private:
    string mStr;
    int mInt;
};
```

You can use `make_from_tuple()` as follows:

```cpp
auto myTuple = make_tuple("Hello world.", 42);
auto foo = make_from_tuple<Foo>(myTuple);
```

The argument given to `make_from_tuple()` does not have to be a tuple, but it has to be something that supports `std::get<>()` and `std::tuple_size()`. Both `std::array` and `std::pair` satisfy these requirements as well.

This function is not that practical for everyday use, but it comes in handy when writing very generic code using templates and template metaprogramming.

## apply

`std::apply()` calls a given callable (function, lambda expression, function object, and so on), passing the elements of a given tuple as arguments. Here is an example:

```cpp
int add(int a, int b) { return a + b; }
...
cout << std::apply(add, std::make_tuple(39, 3)) << endl;
```

As with make_from_tuple(), this function is also meant more for use with generic code using templates and template metaprogramming, than for everyday use.

## FILESYSTEM SUPPORT LIBRARY

C++17 introduces a filesystem support library. Everything is defined in the <filesystem> header, and lives in the std::filesystem namespace. It allows you to write portable code to work with the filesystem. You can use it for querying whether something is a directory or a file, iterating over the contents of a directory, manipulating paths, and retrieving information about files such as their size, extension, creation time, and so on. The two most important parts of the library—paths and directory entries—are introduced in the next sections.

## Path

The basic component of the library is a path. A path can be an absolute or a relative path, and can include a filename or not. For example, the following code defines a couple of paths. Note the use of a raw string literal to avoid having to escape the backslashes.

```cpp
path p1( LR"(D:\\Foo\\Bar)" );
path p2( LR"(D:/Foo/Bar)" );
path p3( LR"(D:\\Foo/Bar/MyFile.txt)" );
path p4( LR"(\\.\\SomeFolder)" );
path p5( LR"(usr/lib/x11)" );
```

When a path is converted to a string (for example by using the c_str() method), or inserted into a stream, it is converted to the native format of the system on which the code is running. For example:

```cpp
path p1( LR"(D:\\Foo\\Bar)" );
path p2( LR"(D:/Foo/Bar)" );
cout << p1 << endl;
cout << p2 << endl;
```

The output is as follows:

```
D:\Foo\Bar
D:\Foo\Bar
```

You can append a component to a path with the append() method, or with operator/=. A path separator is automatically included. For example:

```cpp
path p( LR"(D:\\Foo)" );
p.append( "Bar" );
p /= "Bar";
cout << p << endl;
```

The output is D:\Foo\Bar\Bar.

You can use concat(), or operator+=, to concatenate a string to an existing path. This does not add any path separator. For example:

```cpp
path p( LR"(D:\\Foo)" );
p.concat( "Bar" );
p += "Bar";
cout << p << endl;
```

The output now is D:\FooBar.

> WARNING append() and operator/= automatically add a path separator, while concat() and operator+= do not.

A path supports iterators to iterate over its different components. Here is an example:

```cpp
path p(LR"(C:\Foo\Bar)");
for (const auto& component : p) {
    cout << component << endl;
}
```

The output is as follows:

```
C:
\
Foo
Bar
```

The path interface supports operations such as remove_filename(), replace_filename(), replace_extension(), root_name(), parent_path(), extension(), has_extension(), is_absolute(), is_relative(), and more. Consult a Standard Library reference, see Appendix B, for a full list of all available functionality.

## Directory Entry

A path just represents a directory or a file on a filesystem. A path may refer to a non-existing directory or file. If you want to query an actual directory or file on the filesystem, you need to construct a directory_entry from a path. This construction can fail if the given directory or file does not exist. The directory_entry interface supports operations like is_directory(), is_regular_file(), is_socket(), is_symlink(), file_size(), last_write_time(), and others.

The following example constructs a directory_entry from a path to query the size of a file:

```cpp
path myPath(L"c:/windows/win.ini");
directory_entry dirEntry(myPath);
if (dirEntry.exists() && dirEntry.is_regular_file()) {
    cout << "File size: " << dirEntry.file_size() << endl;
}
```

## Helper Functions

An entire collection of helper functions is available. For example, you can use copy() to copy files or directories, create_directory() to create a new directory on the filesystem, exists() to query whether or not a given directory or file exists, file_size() to get the size of a file, last_write_time() to get the time the file was last modified, remove() to delete a file, temp_directory_path() to get a directory suitable for storing temporary files, space() to query the available space on a filesystem, and more. Consult a Standard Library reference, see Appendix B, for a full list.

The following example prints out the capacity of a filesystem and how much space is still free:

```cpp
space_info s = space("c:\\");
cout << "Capacity: " << s.capacity << endl;
cout << "Free: " << s.free << endl;
```

You can find more examples of these helper functions in the following section on directory iteration.

## Directory Iteration

If you want to recursively iterate over all files and subdirectories in a given directory, you can use the recursive_directory_iterator as follows:

```cpp
void processPath(const path& p)
{
    if (!exists(p)) {
        return;
    }

    auto begin = recursive_directory_iterator(p);
    auto end = recursive_directory_iterator();
    for (auto iter = begin; iter != end; ++iter) {
        const string spacer(iter.depth() * 2, ' ');
        auto& entry = *iter;

        if (is_regular_file(entry)) {
            cout << spacer << "File: " << entry;
            cout << " (" << file_size(entry) << " bytes)" << endl;
        } else if (is_directory(entry)) {
            std::cout << spacer << "Dir: " << entry << endl;
        }
    }
}
```

This function can be called as follows:

```cpp
path p("D:\\Foo\\Bar");
processPath(p);
```

You can also use a directory_iterator to iterate over the contents of a directory and implement the recursion yourself. Here is an example that does the same thing as the previous example but using a directory_iterator instead of a recursive_directory_iterator:

```cpp
void processPath(const path& p, size_t level = 0)
{
    if (!exists(p)) {
        return;
    }

    const string spacer(level * 2, ' ');

    if (is_regular_file(p)) {
        cout << spacer << "File: " << p;
        cout << " (" << file_size(p) << " bytes)" << endl;
    }
```

