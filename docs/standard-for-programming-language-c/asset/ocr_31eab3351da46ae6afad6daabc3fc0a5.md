```
using char_type = charT;
using int_type = typename traits::int_type;
using pos_type = typename traits::pos_type;
using off_type = typename traits::off_type;
using traits_type = traits;
```

# // 27.9.4.1 constructors

```
basic_ofstream();
explicit basic_ofstream(const char* s,
ios_base::openmode mode = ios_base::out);
explicit basic_ofstream(const string& s,
ios_base::openmode mode = ios_base::out);
basic_ofstream(const basic_ofstream& rhs) = delete;
basic_ofstream(basic_ofstream&& rhs);
```

# // 27.9.4.2 assign and swap

```
basic_ofstream& operator=(const basic_ofstream& rhs) = delete;
basic_ofstream& operator=(basic_ofstream&& rhs);
void swap(basic_ofstream& rhs);
```

# // 27.9.4.3 members

```
basic_filebuf<charT, traits>* rdbuf() const;
bool is_open() const;
void open(const char* s, ios_base::openmode mode = ios_base::out);
void open(const string& s, ios_base::openmode mode = ios_base::out);
void close();
private:
basic_filebuf<charT, traits> sb; // exposition only
};
```

```
template <class charT, class traits>
void swap(basic_ofstream<charT, traits>& x,
basic_ofstream<charT, traits>& y);
}
```

1 The class basic_ofstream<charT, traits> supports writing to named files. It uses a basic_filebuf<charT, traits> object to control the associated sequence. For the sake of exposition, the maintained data is presented here as:

+   (1.1) — sb, the filebuf object.

# 27.9.4.1 basic_ofstream constructors

basic_ofstream();

+   1 Effects: Constructs an object of class basic_ofstream<charT, traits>, initializing the base class with basic_ofstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.5.1.1, 27.9.2.1).

```
explicit basic_ofstream(const char* s,
ios_base::openmode mode = ios_base::out);
```

+   2 Effects: Constructs an object of class basic_ofstream<charT, traits>, initializing the base class with basic_ofstream(&sb) and initializing sb with basic_filebuf<charT, traits>() (27.7.5.1.1, 27.9.2.1), then calls rdbuf()->open(s, mode | ios_base::out). If that function returns a null pointer, calls setstate(failbit).