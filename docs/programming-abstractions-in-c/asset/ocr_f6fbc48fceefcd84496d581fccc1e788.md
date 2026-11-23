As an illustration of how these two approaches differ, suppose that you want to design a string counterpart to the `toupper` function in the `<cctype>` library that converts every lowercase character in a string to its uppercase equivalent. One approach is to implement a procedure that changes the contents of the argument string, as follows:

```
void toUpperCaseInPlace(string & str) {
  for (int i = 0; i < str.length(); i++) {
    str[i] = toupper(str[i]);
  }
}
```

An alternative strategy is to write a function that returns an uppercase copy of its argument without changing the original. If you use the iteration and concatenation patterns, such a function might look like this:

```
string toUpperCase(string str) {
  string result = "";
  for (int i = 0; i < str.length(); i++) {
    result += toupper(str[i]);
  }
  return result;
}
```

The strategy that modifies the string in place is more efficient, but the second is more flexible and less likely to cause unexpected results. Having the first version, however, makes it possible to code the second in a more efficient way:

```
string toUpperCase(string str) {
  toUpperCaseInPlace(str);
  return str;
}
```

In this implementation, C++ automatically copies the argument string because it is passed by value. Given that `str` is no longer connected to the argument string in the caller's domain, it is perfectly acceptable to modify it in place and then return a copy back to the caller.

# 3.5 The legacy of C-style strings

In its early years, C++ succeeded in part because it includes all of C as a subset, thereby making it possible to evolve gradually from one language to the other. That design decision, however, means that C++ includes some aspects of C that no longer make sense in a modern object-oriented language, but nonetheless need to be maintained for compatibility.