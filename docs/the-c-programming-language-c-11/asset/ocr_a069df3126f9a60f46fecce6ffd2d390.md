you can separate the first argument from the rest. Here, we do something to the first argument (the head) and then recursively call f() with the rest of the arguments (the tail). The ellipsis, ..., is used to indicate “the rest” of a list. Eventually, of course, tail will become empty and we need a separate function to deal with that.

We can call this f() like this:

```
```cpp
int main()
{
    cout << "first: ";
    f(1,2,2,"hello");

    cout << "second: 
    f(0.2,c,"yuck",0,1,2);
    cout << "n";
}
```
```

This would call f(1,2,2,"hello"), which will call f(2,2,"hello"), which will call f("hello"), which will call f(). What might the call g(head) do? Obviously, in a real program it will do whatever we wanted done to each argument. For example, we could make it write its argument (here, head) to output:

```
```cpp
template<typename T>
void g(T x)
{
    cout<< x << " ";
}
```
```

Given that, the output will be:

```
```
first: 1 2 2 hello
second: 0.2 c yuck! 0 1 2
```
```

It seems that f() is a simple variant of printf() printing arbitrary lists or values – implemented in three lines of code plus their surrounding declarations.

The strength of variadic templates (sometimes just called variadics) is that they can accept any arguments you care to give them. The weakness is that the type checking of the interface is a possibly elaborate template program. For details, see §28.6. For examples, see §3.4.2.4.2 (N-tuples) and Chapter 29 (N-dimensional matrices).

# 3.4.5 Aliases

Surprisingly often, it is useful to introduce a synonym for a type or a template (§6.5). For example, the standard header <cstddef> contains a definition of the alias size_t, maybe:

```
```cpp
using size_t = unsigned int;
```
```

The actual type named size_t is implementation-dependent, so in another implementation size_t may be an unsigned long. Having the alias size_t allows the programmer to write portable code.

It is very common for a parameterized type to provide an alias for types related to their template arguments. For example: