reveals that I'm not alone. There is a chance that starts_with is one of the most implemented functions.

C++20 now finally solves this by adding the so badly missed two member functions starts_with and ends_with to std::string. The former code becomes this:

```
const std::string s{"Hello, C+20"};
if(s.starts_with("Hello")) { printf("Found!\n"); }
if(s.ends_with("C+20")) { printf("Found!\n"); }
```

![](bbox=[0.84, 0.19, 0.88, 0.31])

This code is, to me, now much more clear. We can express our intentions in code. No need to say find and compare the result with not equal to another, maybe less frequently used constant. We can now say what we mean without any negation. Sometimes, if not always, the little things matter so much. Sadly, the also missed function contains did miss the C++20 release time frame.

# Cliff notes

+   - When you need to convert a type bitwise from one type to another with well-defined behavior, use std::bit_cast.
+   - We can use std::endian to detect the endianness at compile-time.
+   - Use std::to_array when you want to create a std::array from a C-style string.
+   - source_location::current is a special new function that gives the source location information of the caller.
+   - Remember that std::source_location::column can return zero, because the value is implementation-defined.
+   - For best performance, always prefer contains for all associative containers when testing whether the container contains a key.
+   - Use starts_with or ends_with for std::string to express your intent.