+   - big
+   - native

While std::endian is a more minor addition, this new type removes the need for macros and, by that, makes our code more robust and cross-platform compatible.

# 10.3 to_array

We already saw std::array a couple of times in this book, and you may know std::array from your daily work even better. This data type provides us with an efficient way of having an array that does not decay to a pointer when passing such an object to a function. std::array further removes the need for sizeof, which is error-prone. Prior to C++17, std::array had another difference, which can be seen as a con. We always needed to specify the size of the std::array:

```
const char cArray[]{"Hello, C++20"}; // Compiler deduces the size
// We need to specify the size
const std::array<char, 13> array{"Hello, C++20"};
```

We can see this both ways. Some of you might say that being explicit is the right thing. Others are happy with the implicit way. In this case, I think the implicit way is acceptable. Why? Because I need that exact string no matter how many characters the string has. Having to write out the size explicitly made me count the characters before, and guess what? I forgot the string termination character on my first attempt. In the case presented here, it is not helpful for me to have that size value, the same way as I do not want to specify the size of a std::string or std::vector. CTAD from C++17 makes that difference go away. Thanks to CTAD, we are able to write the same code in C++17 this way:

```
const char cArray[]{"Hello, C++20"}; // Compiler deduces the size
// Compiler deduces the size and type
const std::array array{"Hello, C++20"};
```

We can omit the type and size and let the compiler deduce both values from the initializer. That can now be seen as superior to a plain C-style array. However, with