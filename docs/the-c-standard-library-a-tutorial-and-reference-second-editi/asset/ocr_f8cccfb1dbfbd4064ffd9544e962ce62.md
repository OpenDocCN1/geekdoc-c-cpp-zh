Similar to append() and insert(), several erase() functions and pop_back() (since C++11) remove characters, and several replace() functions replace characters. For example:

```
std::string s = "i18n"; // s: i18n
s.replace(1,2,"internationalizatio"); // s: internationalization
s.erase(13); // s: international
s.erase(7,5); // s: internal
s.pop_back(); // s: interna (since C++11)
s.replace(0,2,"ex"); // s: externa
```

You can use resize() to change the number of characters. If the new size that is passed as an argument is less than the current number of characters, characters are removed from the end. If the new size is greater than the current number of characters, characters are appended at the end. You can pass the character that is appended if the size of the string grows. If you don't, the default constructor for the character type is used (which is the '\0' character for type char).

# 13.2.9 Substrings and String Concatenation

You can extract a substring from any string by using the substr() member function. For example:

```
std::string s("interchangeability");
s.substr() // returns a copy of s
s.substr(11) // returns string("ability")
s.substr(5,6) // returns string("change")
s.substr(s.find('c')) // returns string("changeability")
```

You can use operator+ to concatenate two strings or C-strings or one of those with single characters For example, the statements

```
std::string s1("enter");
std::string s2("nation");
std::string i18n;
i18n = 'i' + s1.substr(1) + s2 + "aliz" + s2.substr(1);
std::cout << "i18n means: " + i18n << std::endl;
```

have the following output:

```
i18n means: internationalization
```

Since C++11, operator + is also overloaded for strings that are rvalue references to support the move semantics. Thus, if a string argument passed to operator + is no longer needed afterward, you should use move() to pass it to the operator. For example:

```
string foo()
{
    std::string s1("international");
    std::string s2("ization");
```