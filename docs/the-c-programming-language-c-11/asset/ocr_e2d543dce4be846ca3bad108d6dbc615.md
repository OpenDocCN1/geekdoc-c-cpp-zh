If you must use a macro, use the scope resolution operator, ::, when referring to global names (§6.3.4) and enclose occurrences of a macro argument name in parentheses whenever possible. For example:

```
```cpp
#define MIN(a,b) (((a)<(b))?(a):(b))
```
```

This handles the simpler syntax problems (which are often caught by compilers), but not the problems with side effects. For example:

```
```cpp
int x = 1;
int y = 10;
int z = MIN(x++ , ++y); // x becomes 3; y becomes 11
```
```

If you must write macros complicated enough to require comments, it is wise to use /* -style comments because old C preprocessors that do not know about // comments are sometimes used as part of C++ tools. For example:

```
```cpp
#define M2(a) something(a) /* thoughtful comment */
```
```

Using macros, you can design your own private language. Even if you prefer this “enhanced language” to plain C++, it will be incomprehensible to most C++ programmers. Furthermore, the preprocessor is a very simple-minded macro processor. When you try to do something nontrivial, you are likely to find it either impossible or unnecessarily hard to do. The auto constexpr, const, decltype, enum, inline, lambda expressions, namespace, and template mechanisms can be used as better-behaved alternatives to many traditional uses of preprocessor constructs. For example:

```
```cpp
const int answer = 42;

template<class T>
inline const T& min(const T& a, const T& b)
{
    return (a<b)?a:b;
}
```
```

When writing a macro, it is not unusual to need a new name for something. A string can be created by concatenating two strings using the ## macro operator. For example:

```
```cpp
#define NAME2(a,b) a##b
```
```

```
```cpp
int NAME2(hack,cah)();
```
```

will produce

```
```cpp
int hackcah();
```
```

A single # before a parameter name in a replacement string means a string containing the macro argument. For example:

```
```cpp
#define printx(x) cout << #x << " = " << x << '\n';
```
```

```
```cpp
int a = 7;
string str = "asdf";
```
```