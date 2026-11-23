
Normally you have to escape the double quotes as follows:

```
println("Hello \"World\"!");
```

With a raw string literal, you can avoid the need to escape the quotes. A raw string literal starts with `R"(` and ends with `)"`:

```
println(R"("Hello World!")");
```

If you need a string consisting of multiple lines, without raw string literals, you need to embed `\n` escape sequences in your string where you want to start a new line. Here's an example:

```
println("Line 1\nLine 2");
```

The output is as follows:

Line 1
Line 2

With a raw string literal, instead of using `\n` escape sequences to start new lines, you can simply press Enter to start real physical new lines in your source code as follows. The output is the same as the previous code snippet using the embedded `\n`.

```
println(R"( Line 1
Line 2)");
```

Escape sequences are ignored in raw string literals. For example, in the following raw string literal, the `\t` escape sequence is not replaced with a tab character but is kept as the sequence of a backslash followed by the letter `t`:

```
println(R"(Is the following a tab character? \t)");
```

This outputs the following:

Is the following a tab character? \t

Because a raw string literal ends with `)"`, you cannot embed a `)"` in your string using this syntax. For example, the following string is not valid because it contains the `)"` sequence in the middle of the string:

```
println(R"(Embedded )" characters)"); // Error!
```

If you need embedded `)"` characters, you need to use the extended raw string literal syntax, which is as follows:

```
R"d-char-sequence(r-char-sequence)d-char-sequence"
```

The `r-char-sequence` is the actual raw string. The `d-char-sequence` is an optional delimiter sequence, which should be the same at the beginning and at the end of the raw string literal. This delimiter sequence can have at most 16 characters. You should choose this delimiter sequence as a sequence that will not appear in the middle of your raw string literal.

The previous example can be rewritten using a unique delimiter sequence as follows:

```
println(R"-(Embedded )" characters)-");
```

Raw string literals make it easier to work with database querying strings, regular expressions, file paths, and so on. Regular expressions are discussed in Chapter 21, “String Localization and Regular Expressions.”

## The C++ std::string Class

C++ provides a much-improved implementation of the concept of a string as part of the Standard Library. In C++, std::string is a class (actually an instantiation of the std::basic_string class template) that supports many of the same functionalities as the <cstring> functions, but that takes care of memory locations for you. The string class is defined in <string>, and lives in the std namespace. It has already been introduced in the previous chapter, but now it’s time to take a closer look at it.

## What is Wrong with C-Style Strings?

To understand the necessity of the C++ string class, consider the advantages and disadvantages of C-style strings.

### Advantages:

- They are simple, making use of the underlying basic character type and array structure.
- They are lightweight, taking up only the memory that they need if used properly.
- They are low level, so you can easily manipulate and copy them as raw memory.
- If you’re a C programmer—why learn something new?

### Disadvantages:

- They require incredible efforts to simulate a first-class string data type.
- They are unforgiving and susceptible to difficult-to-find memory bugs.
- They don’t leverage the object-oriented nature of C++.
- They require knowledge of their underlying representation on the part of the programmer.

The preceding lists were carefully constructed to make you think that perhaps there is a better way. As you’ll learn, C++ strings solve all the problems of C-style strings and render most of the arguments about the advantages of C strings over a first-class data type irrelevant.

## Using the std::string Class

Even though string is a class, you can almost always treat it as if it were a built-in type. In fact, the more you think of it that way, the better off you are. Through the magic of operator overloading, C++ strings are much easier to use than C-style strings. The next two sections start the discussion by demonstrating how operator overloading makes it easy to concatenate and compare strings. Subsequent sections discuss how C++ strings handle memory, their compatibility with C-style strings, and some of the built-in operations you can perform on strings.

## Concatenating Strings

The + operator is redefined for strings to mean “string concatenation.” The following code produces 1234:

```
string a { "12" };
string b { "34" };
string c { a + b }; // c is "1234"
```

The += operator is also overloaded to allow you to easily append a string:

```
a += b; // a is "1234"
```

## Comparing Strings

Another problem with C strings is that you cannot use == to compare them. Suppose you have the following two strings:

```
char a[] { "12" };
char b[] { "12" };
```

Writing a comparison as follows always returns false, because it compares the pointer values, not the contents of the strings:

```
if (a == b) { /* ... */ }
```

Note that C arrays and pointers are related. You can think of C arrays, like the b array in the example, as pointers to the first element in the array. Chapter 7, “Memory Management,” goes deeper in on the array-pointer duality.

To compare C strings, you have to write something like so:

```
if (strcmp(a, b) == 0) { /* ... */ }
```

Furthermore, there is no way to use <, <>, >, or > to compare C strings, so strcmp() performs a three-way comparison, returning a value less than 0, 0, or a value greater than 0, depending on the lexicographic ordering relationship of the strings. This results in clumsy and hard-to-read code, which is also error-prone.

With C++ strings, comparison operators (==, !=, <, and so on) are all overloaded to work on the actual characters of the string. For example:

```
string a { "Hello" };
string b { "World" };
println("{} < {} = {}", a, b, a < b); // 'Hello' < 'World' = true
println("{} > {} = {}", a, b, a > b); // 'Hello' > 'World' = false
```

The C++ string class additionally provides a compare() member function that behaves like strcmp() and has a similar return type. Here is an example:

```
string a { "12" };
string b { "34" };
auto result { a.compare(b) };
if (result < 0) { println("less"); }
if (result > 0) { println("greater"); }
if (result == 0) { println("equal"); }
```

Just as with strcmp(), this is cumbersome to use. You need to remember the exact meaning of the return value. Furthermore, since the return value is just an integer, it is easy to forget the meaning of this integer and to write the following wrong code to compare for equality:

```
if (a.compare(b)) { println("equal"); }
```

compare() returns 0 for equality, anything else for non-equality. So, this line of code does the opposite of what it was intended to do, that is, it outputs "equal" for non-equal strings! If you just want to check whether two strings are equal, do not use compare(), but simply ==.

Since C++20, this is improved with the three-way comparison operator, introduced in Chapter 1. The string class has full support for this operator. Here’s an example:

```
auto result = { a <=> b };
if (is_gt(result)) { println("greater"); }
if (is_lt(result)) { println("less"); }
if (is_eq(result)) { println("equal"); }
```

## Memory Handling

As the following code shows, when string operations require extending the string, the memory requirements are automatically handled by the string class, so memory overruns are a thing of the past. This code snippet also demonstrates that individual characters can be accessed with the square brackets operator, [], just as with C-style strings.

```
string myString { "hello" };
myString += " there";
string myOtherString{ myString };
if (myString == myOtherString) {
myOtherString[0] = 'W';
}
println("{}", myString);
println("{}", myOtherString);
```

The output of this code is shown here:

```
hello, there
Hello, there
```

There are several things to note in this example. One point is that there are no memory leaks even though strings are allocated and resized in a few places. All of these string objects are created as stack variables. While the string class certainly has a bunch of allocating and resizing to do, the string destructors clean up this memory when string objects go out of scope. How exactly destructors work is explained in detail in Chapter 8, “Gaining Proficiency with Classes and Objects.”

Another point to note is that the operators work the way you want them to work. For example, the == operator copies the strings, which is most likely what you want. If you are used to working with array-based strings, this will be either refreshingly liberating for you or somewhat confusing. Don’t worry—once you learn to trust the string class to do the right thing, life gets so much easier.

## Compatibility with C-Style Strings

For compatibility, you can use the c_str() member function on a string to get a const char pointer, representing a C-style string. However, the returned const pointer becomes invalid whenever the string to perform any memory reallocation or when the string object is destroyed. You should call the member function just before using the result so that it accurately reflects the current contents of the string, and you must never return the result of c_str() called on a stack-based string object from a function.
