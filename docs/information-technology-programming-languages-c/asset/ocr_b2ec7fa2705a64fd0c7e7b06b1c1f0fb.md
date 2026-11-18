# 30.6.3.2 basic_streambuf public member functions

# 30.6.3.2.1 Locales

```
locale pubimbue(const locale& loc);
```

+   1 Postconditions: loc == getloc().

+   2 Effects: Calls imbue(loc).

+   3 Returns: Previous value of getloc().

```
locale getloc() const;
```

+   4 Returns: If pubimbue() has ever been called, then the last value of loc supplied, otherwise the current global locale, locale(), in effect at the time of construction. If called after pubimbue() has been called but before pubimbue has returned (i.e., from within the call of imbue()) then it returns the previous value.

# 30.6.3.2.2 Buffer management and positioning

```
basic_streambuf* pubsetbuf(char_type* s, streamsize n);
```

+   1 Returns: setbuf(s, n).

```
pos_type pubseekoff(off_type off, ios_base::seekdir way,
ios_base::openmode which
= ios_base::in | ios_base::out);
```

+   2 Returns: seekoff(off, way, which).

```
pos_type pubseekpos(pos_type sp,
ios_base::openmode which
= ios_base::in | ios_base::out);
```

+   3 Returns: seekpos(sp, which).

```
int pubsync();
```

+   4 Returns: sync().

# 30.6.3.2.3 Get area

```
streamsize in_avail();
```

+   1 Returns: If a read position is available, returns egptr() - gptr(). Otherwise returns showmanyc() (30.6.3.4.3).

```
int_type snextc();
```

+   2 Effects: Calls sbumpc().

+   3 Returns: If that function returns traits::eof(), returns traits::eof(). Otherwise, returns sgetc().

```
int_type sbumpc();
```

+   4 Returns: If the input sequence read position is not available, returns uflow(). Otherwise, returns traits::to_int_type(*gptr()) and increments the next pointer for the input sequence.

```
int_type sgetc();
```

+   5 Returns: If the input sequence read position is not available, returns underflow(). Otherwise, returns traits::to_int_type(*gptr()).