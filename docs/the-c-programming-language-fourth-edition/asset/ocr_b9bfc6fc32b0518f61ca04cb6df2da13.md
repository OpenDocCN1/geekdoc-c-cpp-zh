+   • We use rvalue references to implement a “destructive read” for optimization of what would otherwise have required a copy.

+   • We use a const lvalue reference to prevent modification of an argument.

An object referred to by an rvalue reference is accessed exactly like an object referred to by an lvalue reference or an ordinary variable name. For example:

```
```cpp
string f(string&& s)
{
if (s.size())
s[0] = toupper(s[0]);
return s;
}
```
```

Sometimes, a programmer knows that an object won’t be used again, even though the compiler does not. Consider:

```
```cpp
template<class T>
swap(T& a, T& b)
// "old-style swap"
{
T tmp {a}; // now we have two copies of a
a = b;
```
```