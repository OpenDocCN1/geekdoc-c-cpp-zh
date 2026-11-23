```
double value2;
auto [ptr2, error2] { from_chars(out.data(), out.data() + out.size(), value2) };
if (error2 == errc()) {
 if (value1 == value2) {
 println("Perfect roundtrip");
 } else {
 println("No perfect roundtrip!?");
 }
}
```

# The std::string_view Class

Before C++17, there was always a dilemma of choosing the parameter type for a function that accepted a read-only string. Should it be a const char*? In that case, if a client had an std::string available, they had to call c_str() or data() on it to get a const char*. Even worse, the function would lose the nice object-oriented aspects of string and all its nice helper member functions. Maybe the parameter could instead be a const string&? In that case, you always needed a string. If you passed a string literal, for example, the compiler silently created a temporary string object that contained a copy of your string literal and passed a reference to that object to your function, so there was a bit of overhead. Sometimes people would write multiple overloads of the same function—one that accepted a const char* and another that accepted a const string&—but that was obviously a less-than-elegant solution.

Since C++17, all those problems are solved with the introduction of the std::string_view class, which is an instantiation of the std::basic_string_view class template, and defined in string_view. A string_view is basically a drop-in replacement for const string& but without the overhead. It never copies strings! A string_view provides a read-only view of a string and supports an interface similar to string, including the contains() member function introduced in C++23. One exception is the absence of c_str(), but data() is available. On the other hand, string_view does add the member functions remove_prefix(size_t) and remove_suffix(size_t), which shrink a string by advancing the starting pointer by a given offset or by moving the end pointer backward by a given offset. Just like for string, starting with C++23, constructing a string_view from nullptr results in a compilation error.

If you know how to use std::string, then using a string_view is straightforward, as the following example code demonstrates. The extractExtension() function extracts and returns from a given filename the extension including the dot character. Note that string_views are usually passed by value because they are extremely cheap to copy. They just contain a pointer to, and the length of, a string. The rfind() member function searches a string for another given string or character starting from the back. The substr() member function called on a string_view returns a string_view, which is passed to a string constructor to convert it to a string and then returned from the function.

```
string extractExtension(string_view filename)
{
 // Return a copy of the extension.
 return string { filename.substr(filename.rfind('.')) };
 }
```