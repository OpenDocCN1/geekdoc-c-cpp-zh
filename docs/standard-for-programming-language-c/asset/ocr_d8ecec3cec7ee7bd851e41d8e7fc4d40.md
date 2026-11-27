```
public:
    using char_type       = charT;
    using int_type        = typename traits::int_type;
    using pos_type        = typename traits::pos_type;
    using off_type        = typename traits::off_type;
    using traits_type     = traits;
    using allocator_type  = Allocator;
```

# // 27.8.3.1 constructors

```
explicit basic_istringstream(
    ios_base::openmode which = ios_base::in);
explicit basic_istringstream(
    const basic_string<charT, traits, Allocator>& str,
    ios_base::openmode which = ios_base::in);
basic_istringstream(basic_istringstream&& rhs) = delete;
basic_istringstream(const basic_istringstream& rhs) = delete;
```

# // 27.8.3.2, assign and swap

```
basic_istringstream& operator=(const basic_istringstream& rhs) = delete;
basic_istringstream& operator=(basic_istringstream&& rhs);
void swap(basic_istringstream& rhs);
```

# // 27.8.3.3, members

```
basic_stringbuf<charT, traits, Allocator>* rdbuf() const;

basic_string<charT, traits, Allocator> str() const;

void str(const basic_string<charT, traits, Allocator>& s);

private:
    basic_stringbuf<charT, traits, Allocator> sb; // exposition only
};
```

```
template <class charT, class traits, class Allocator>
    void swap(basic_istringstream<charT, traits, Allocator>& x,
              basic_istringstream<charT, traits, Allocator>& y);
}
```

1 The class basic_istringstream<charT, traits, Allocator> supports reading objects of class basic_string<charT, traits, Allocator>. It uses a basic_stringbuf<charT, traits, Allocator> object to control the associated storage. For the sake of exposition, the maintained data is presented here as:

--- sb, the stringbuf object.

# 27.8.3.1 basic_istringstream constructors [istringstream.cons]

```
explicit basic_istringstream(ios_base::openmode which = ios_base::in);
```

1 Effects: Constructs an object of class basic_istringstream<charT, traits>, initializing the base class with basic_istream(&sb) and initializing sb with basic_stringbuf<charT, traits, Allocator>(which | ios_base::in) (27.8.2.1).

```
explicit basic_istringstream(
    const basic_string<charT, traits, Allocator>& str,
    ios_base::openmode which = ios_base::in);
```

2 Effects: Constructs an object of class basic_istringstream<charT, traits>, initializing the base class with basic_istream(&sb) and initializing sb with basic_stringbuf<charT, traits, Allocator>(str, which | ios_base::in) (27.8.2.1).