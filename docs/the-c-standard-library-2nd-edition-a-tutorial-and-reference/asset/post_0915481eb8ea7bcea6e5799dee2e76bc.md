
and is interpreted as the number 0 or the character with value 0 if the operation is overloaded for a single integral type. So you should always use nullptr or char* pointers.

There are three possible ways to convert the contents of the string into a raw array of characters or C-string:

- 1. data() and c_str() return the contents of the string as an array of characters. The array includes the end-of-string character at position [size()], so for strings, the result is a valid C-string including '\0'. Note that before C++11, the return type of data() was not a valid C-string, because no '\0' character was guaranteed to get appended.

- 2. copy() copies the contents of the string into a character array provided by the caller. An '\0' character is not appended. Note that data() and c_str() return an array that is owned by the string. Thus, the caller must not modify or free the memory. For example:

```
std::string s("12345");
atoi(s.c_str()) // convert string into integer
f(s.data(), s.length()) // call function for a character array
// and the number of characters

char buffer[100];
s.copy(buffer, 100); // copy at most 100 characters of s into buffer
s.copy(buffer, 100, 2); // copy at most 100 characters of s into buffer
// starting with the third character of s
```

You usually should use strings in the whole program and convert them into C-strings or character arrays only immediately before you need the contents as type char*. Note that the return value of c_str() and data() is valid only until the next call of a nonconstant member function for the same string:

```
std::string s;
...
foo(s.c_str()); // s.c_str() is valid during the whole statement

const char* p;
p = s.c_str(); // p refers to the contents of s as a C-string
foo(p); // OK (p is still valid)
s += "ext"; // invalidates p
foo(p); // ERROR: argument p is not valid
```

## 13.2.5 Size and Capacity

To use strings effectively and correctly, you need to understand how the size and capacity of strings cooperate. For strings, three "sizes" exist:

- 1. `size()` and `length()` are equivalent functions that return the current number of characters of the string.⁵

The `empty()` member function is a shortcut for checking whether the number of characters is zero. Thus, it checks whether the string is empty. Because it might be faster, you should use `empty()` instead of `length()` or `size()`.

- 2. `max_size()` returns the maximum number of characters a string may contain. A string typically contains all characters in a single block of memory, so there might be relevant restrictions on PCs. Otherwise, this value usually is the maximum value of the type of the index less one. It is “less or” for two reasons: (a) The maximum value itself is `npos`, and (b) an implementation might append ‘\0’ internally at the end of the internal buffer so that it simply returns that buffer when the string is used as a C-string (for example, by `c_str()`). Whenever an operation results in a string that has a length greater than `max_size()`, the class throws `length_error`.

- 3. `capacity()` returns the number of characters a string could contain without having to reallocate its internal memory.

Having sufficient capacity is important for two reasons:

- 1. Reallocation invalidates all references, pointers, and iterators that refer to characters of the string.

- 2. Reallocation takes time.

Thus, the capacity must be taken into account if a program uses pointers, references, or iterators that refer to a string or to characters of a string, or if speed is a goal.

The member function `reserve()` is provided to avoid reallocations. `reserve()` lets you reserve a certain capacity before you really need it to ensure that references are valid as long as the capacity is not exceeded:

```
std::string s; // create empty string
s.reserve(80); // reserve memory for 80 characters
```

The concept of capacity for strings is, in principle, the same as for vector containers (see Section 7.3.1, page 270). However, there is one big difference: Unlike with vectors, calling `reserve()` for strings might be a call to shrink the capacity. Calling `reserve()` with an argument that is less than the current capacity is, in effect, a nonbinding shrink-to-fit request. If the argument is less than the current number of characters, it is a nonbinding shrink-to-fit request. Thus, although you might want to shrink the capacity, it is not guaranteed to happen. The default value of `reserve()` for string is 0. So, a call of `reserve()` without any argument is always a nonbinding shrink-to-fit request:

s.reserve(); // "would like to shrink capacity to fit size"

Since C++11, `shrink_to_fit()` provides the same effect:

```
s.shrink_to_fit(); // "would like to shrink capacity to fit current size" (C++11)
```

A call to shrink capacity is nonbinding because how to reach an optimal performance is implementation-defined. Implementations of the string class might have different design approaches with respect to speed and memory usage. Therefore, implementations might increase capacity in larger steps and might never shrink the capacity.

The standard, however, specifies that capacity may shrink only because of a call of reserve() or shrink_to_fit(). Thus, it is guaranteed that references, pointers, and iterators remain valid even when characters are deleted or modified, provided that they refer to characters having a position that is before the manipulated characters.

⁵ In this case, two member functions do the same thing because `length()` returns the length of the string, as `strlen()` does for ordinary C-strings, whereas `size()` is the common member function for the number of elements according to the concept of the STL.

## 13.2.6 Element Access

A string allows you to have read or write access to the characters it contains. You can access a single character via the subscript operator [] and the at() member function. Since C++11, front() and back() are provided to also access the first and last character, respectively.

All these operations return a reference to the character at the position of the passed index, which is a constant character if the string is constant. As usual, the first character has index 0, and the last character has index length()-1. However, note the following differences:

- Operator [] does not check whether the index passed as argument is valid; at() does. If called with an invalid index, at() throws an out_of_range exception. If operator [] is called with an invalid index, the behavior is undefined. The effect might be an illegal memory access that might then cause some nasty side effects or a crash (you're lucky if the result is a crash, because then you know that you did something wrong).

- In general, the position after the last character is valid. Thus, the current number of characters is a valid index. The operator returns the value that is generated by the default constructor of the character type. Thus, for objects of type string it returns the char '\0'.6

- front() is equivalent to [0], which means that for empty strings the character representing the end of the string ('\0' for strings) is returned.

- For at(), the current number of characters is not a valid index.

- When called for an empty string, back() results in undefined behavior.

For example:

```
const std::string cs("nico"); // cs contains: 'n' 'i' 'c' 'o'
std::string s("abcde"); // s contains: 'a' 'b' 'c' 'd' 'e'
std::string t; // t contains no character (is empty)

s[2] // yields 'c' as char&
s.at(2) // yields 'c' as char&
s.front() // yields 'a' as char&
cs[2] // yields 'i' as const char&
cs.back() // yields 'o' as const char&
```

6 Before C++11, for the nonconstant version of operator [], the current number of characters was an invalid index. Using it did result in undefined behavior.

```
s[100]    // ERROR: undefined behavior
s.at(100) // throws out_of_range
t.front() // yields '\0'
t.back()  // ERROR: undefined behavior

s[s.length()]    // yields '\0' (undefined behavior before C++11)
cs[cs.length()]  // yields '\0'
s.at(s.length()) // throws out_of_range
cs.at(cs.length()) // throws out_of_range
```

To enable you to modify a character of a string, the nonconstant versions of [], at(), front(), and back() return a character reference. Note that this reference becomes invalid on reallocation:

```
std::string s("abcde"); // s contains: 'a' 'b' 'c' 'd' 'e'

char& r = s[2];    // reference to third character
char* p = &s[3];   // pointer to fourth character

r = 'X';           // OK, s contains: 'a' 'b' 'X' 'd' 'e'
*p = 'Y';          // OK, s contains: 'a' 'b' 'X' 'Y' 'e'

s = "new long value"; // reallocation invalidates r and p

r = 'X';           // ERROR: undefined behavior
*p = 'Y';          // ERROR: undefined behavior
```

Here, to avoid runtime errors, you would have had to reserve() enough capacity before r and p were initialized.

References, pointers, and iterators that refer to characters of a string may be invalidated by the following operations:

- If the value is swapped with swap()

- If a new value is read by operator>>() or getline()

- If any nonconstant member function is called, except operator [], at(), begin(), end(), rbegin(), and rend()

See Section 13.2.14, page 684, for details about string iterators.

## 13.2.7 Comparisons

The usual comparison operators are provided for strings. The operands may be strings or C-strings:

```
std::string s1, s2;
...
```

7 Before C++11, data() and c_str() also could invalidate references, iterators, and pointers to strings.
