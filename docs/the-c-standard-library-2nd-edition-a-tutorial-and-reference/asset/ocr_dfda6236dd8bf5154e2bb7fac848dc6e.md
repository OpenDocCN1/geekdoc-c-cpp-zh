```
```cpp
s.append(aString);            // append "othello" (equivalent to operator +=)
s.append(aString,1,3);        // append "the"
s.append(aString,2,std::string::npos); // append "hello"

s.append("two\nlines");       // append C-string (equivalent to operator +=)
s.append("nico",5);           // append character array: 'n' 'i' 'c' 'o' '\0'
s.append(5,'x');              // append five characters: 'x' 'x' 'x' 'x' 'x'

s.push_back('n');             // append single character (equivalent to operator +=)
```
```

Operator += appends single-argument values, including initializer lists of characters since C++11. append() is overloaded for different arguments. One version of append() lets you append a range of characters specified by two iterators (see Section 13.2.14, page 684). The push_back() member function is provided for back inserters so that STL algorithms are able to append characters to a string (see Section 9.4.2, page 455, for details about back inserters and Section 13.2.14, page 688, for an example of their use with strings).

Similar to append(), several insert() member functions enable you to insert characters. These functions require the index of the character, after which the new characters are inserted:

```
```cpp
const std::string aString("age");
std::string s("p");

s.insert(1,aString);          // s: page
s.insert(1,"ersifl");         // s: persiflage
```
```

Note that no insert() member function is provided to pass the index and a single character. Thus, you must pass a string or an additional number:

```
```cpp
s.insert(0,' ');              // ERROR
s.insert(0," ");              // OK
```
```

You might also try

```
```cpp
s.insert(0,1,' ');              // ERROR: ambiguous
```
```

However, this results in a nasty ambiguity because insert() is overloaded for the following signatures:

```
```cpp
insert (size_type idx, size_type num, charT c);   // position is index
insert (iterator pos, size_type num, charT c);   // position is iterator
```
```

For type string, size_type is usually defined as unsigned, and iterator is often defined as char*. In this case, the first argument 0 has two equivalent conversions. So, to get the correct behavior, you have to write:

```
```cpp
s.insert(std::string::size_type)0,1,' ');              // OK
```
```

The second interpretation of the ambiguity described above is an example of the use of iterators to insert characters. If you wish to specify the insert position as an iterator, you can do it in three ways: insert a single character, insert a certain number of the same character, and insert a range of characters specified by two iterators (see Section 13.2.14, page 684).