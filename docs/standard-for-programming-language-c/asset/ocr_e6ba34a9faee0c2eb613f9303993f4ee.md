without completing its actions, otherwise it does not throw anything and treat as an error.

# 27.7.5.1.1 basic_ostream constructors

```
explicit basic_ostream(basic_streambuf<charT, traits>* sb);
```

+   1 Effects: Constructs an object of class basic_ostream, initializing the base class subobject with basic_ios<charT, traits>::init(sb) (27.5.5.2).

+   2 Postconditions: rdbuf() == sb.

```
basic_ostream(basic_ostream&& rhs);
```

+   3 Effects: Move constructs from the rvalue rhs. This is accomplished by default constructing the base class and calling basic_ios<charT, traits>::move(rhs) to initialize the base class.

```
virtual ~basic_ostream();
```

+   4 Effects: Destroys an object of class basic_ostream.

+   5 Remarks: Does not perform any operations on rdbuf().

# 27.7.5.1.2 Class basic_ostream assign and swap

```
basic_ostream& operator=(basic_ostream&& rhs);
```

+   1 Effects: As if by swap(rhs).

+   2 Returns: *this.

```
void swap(basic_ostream& rhs);
```

+   3 Effects: Calls basic_ios<charT, traits>::swap(rhs).

# 27.7.5.1.3 Class basic_ostream::sentry

```
namespace std {
template <class charT, class traits = char_traits<charT>>
class basic_ostream<charT, traits>::sentry {
bool ok_; // exposition only
public:
explicit sentry(basic_ostream<charT, traits>& os);
~sentry();
explicit operator bool() const { return ok_; }
sentry(const sentry&) = delete;
sentry& operator=(const sentry&) = delete;
};
```

+   1 The class sentry defines a class that is responsible for doing exception safe prefix and suffix operations.

```
explicit sentry(basic_ostream<charT, traits>& os);
```

+   2 If os.good() is nonzero, prepares for formatted or unformatted output. If os.tie() is not a null pointer, calls os.tie()->flush().318)

+   3 If, after any preparation is completed, os.good() is true, ok_ == true otherwise, ok_ == false. During preparation, the constructor may call setstate(failbit) (which may throw ios_base::failure (27.5.5.4))319)

318) The call os.tie()->flush() does not necessarily occur if the function can determine that no synchronization is necessary.

319) The sentry constructor and destructor can also perform additional implementation-dependent operations.