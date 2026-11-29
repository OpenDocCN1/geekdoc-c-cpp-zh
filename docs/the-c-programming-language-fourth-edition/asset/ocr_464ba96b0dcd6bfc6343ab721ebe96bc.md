```
if (!is_floating_point<T>()) throw runtime_error("Bad printf() format"); break;

```
}
```
```

# 812 Metaprogramming

# Chapter 28

```
```c++
std::cout << value;

// use first non-for mat argument

return printf(++s, args...);

// do a recursive call with the tail of the argument list
}

std::cout << *s++;
}

throw std::runtime_error("extra arguments provided to printf");
}
```
```

The standard library provides **std::is_integral** and **std::is_floating_point**, but you'd hav e to craft

**Is_C_style_string** yourself.

# 28.6.2 Technical Details

If you are familiar with functional programming, you should find the **printf()** example (§28.6) an unusual notation for a pretty standard technique. If not, here are minimal technical examples that might help.
First, we can declare and use a simple variadic template function:
**template<typename... Types>**