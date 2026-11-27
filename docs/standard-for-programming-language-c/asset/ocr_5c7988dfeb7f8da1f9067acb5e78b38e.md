```
explicit basic_ofstream(const string& s,
 ios_base::openmode mode = ios_base::out);
```

Effects: The same as basic_ofstream(s.c_str(), mode).

```
basic_ofstream(basic_ofstream&& rhs);
```

Effects: Move constructs from the value rhs. This is accomplished by move constructing the base class, and the constructed basic_filebuf. Next basic_ostream<charT, traits>::set_rdbuf(&sb) is called to install the contained basic_filebuf.

# 27.9.4.2 Assign and swap

```
basic_ofstream& operator=(basic_ofstream&& rhs);
```

+   1 Effects: Move assigns the base and members of *this from the base and corresponding members of rhs.

+   2 Returns: *this.

```
void swap(basic_ofstream& rhs);
```

+   3 Effects: Exchanges the state of *this and rhs by calling basic_ostream<charT, traits>::swap(rhs) and sb.swap(rhs.sb).

```
template <class charT, class traits>
void swap(basic_ofstream<charT, traits>& x,
 basic_ofstream<charT, traits>& y);
```

+   4 Effects: As if by x.swap(y).

# 27.9.4.3 Member functions

```
basic_filebuf<charT, traits>* rdbuf() const;
```

+   1 Returns: const_cast<basic_filebuf<charT, traits>*>(&sb).

```
bool is_open() const;
```

+   2 Returns: rdbuf()->is_open().

```
void open(const char* s, ios_base::openmode mode = ios_base::out);
```

+   3 Effects: Calls rdbuf()->open(s, mode | ios_base::out). If that function does not return a null pointer calls clear(), otherwise calls setstate(failbit) (which may throw ios_base::failure) (27.5.5.4).

```
void close();
```

+   4 Effects: Calls rdbuf()->close() and, if that function fails (returns a null pointer), calls setstate(failbit) (which may throw ios_base::failure) (27.5.5.4).

```
void open(const string& s, ios_base::openmode mode = ios_base::out);
```

+   5 Effects: Calls open(s.c_str(), mode).

# 27.9.5 Class template basic_fstream

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_fstream : public basic_iostream<charT, traits> {
public:
using char_type = charT;
```