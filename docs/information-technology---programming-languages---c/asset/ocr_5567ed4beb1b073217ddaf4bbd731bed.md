```
basic_filebuf<charT,traits> sb; // exposition only
};

template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
        basic_fstream<charT, traits>& y);
}
```

1 The class template `basic_fstream<charT,traits>` supports reading and writing from named files. It uses a `basic_filebuf<charT,traits>` object to control the associated sequences. For the sake of exposition, the maintained data is presented here as:
— sb, the `basic_filebuf` object.

# 27.9.1.15 basic_fstream constructors

```
basic_fstream();
```

+   1 Effects: Constructs an object of class `basic_fstream<charT,traits>`, initializing the base class with `basic_iostream(&sb)` and initializing `sb` with `basic_filebuf<charT,traits>()`

```
explicit basic_fstream(const char* s,
       ios_base::openmode mode = ios_base::in|ios_base::out);
```

+   2 Effects: Constructs an object of class `basic_fstream<charT, traits>`, initializing the base class with `basic_iostream(&sb)` and initializing `sb` with `basic_filebuf<charT, traits>()`. Then calls `rdbuf()->open(s, mode)`. If that function returns a null pointer, calls `setstate(failbit)`.

```
explicit basic_fstream(const string& s,
       ios_base::openmode mode = ios_base::in|ios_base::out);
```

+   3 Effects: The same as `basic_fstream(s.c_str(), mode)`;

```
basic_fstream(basic_fstream&& rhs);
```

+   4 Effects: Move constructs from the rvalue `rhs`. This is accomplished by move constructing the base class, and the contained `basic_filebuf`. Next `basic_istream<charT,traits>::set_rdbuf(&sb)` is called to install the contained `basic_filebuf`.

# 27.9.1.16 Assign and swap

```
basic_fstream& operator=(basic_fstream& rhs);
```

+   1 Effects: Move assigns the base and members of `*this` from the base and corresponding members of `rhs`.

+   2 Returns: `*this`.

```
void swap(basic_fstream& rhs);
```

+   3 Effects: Exchanges the state of `*this` and `rhs` by calling `basic_istream<charT,traits>::swap(rhs)` and `sb.swap(rhs.sb)`.

```
template <class charT, class traits>
void swap(basic_fstream<charT, traits>& x,
        basic_fstream<charT, traits>& y);
```

+   4 Effects: `x.swap(y)`.

§ 27.9.1.16