# 27.6.3.2.2 Buffer management and positioning [streambuf.buffer]

```
basic_streambuf<char_type,traits>* pubsetbuf(char_type* s, streamsize n);
```

+   1 Returns: setbuf(s, n).

```
pos_type pubseekoff(off_type off, ios_base::seekdir way, ios_base::openmode which = ios_base::in | ios_base::out);
```

+   2 Returns: seekoff(off, way, which).

```
pos_type pubseekpos(pos_type sp, ios_base::openmode which = ios_base::in | ios_base::out);
```

+   3 Returns: seekpos(sp, which).

```
int pubsync();
```

+   4 Returns: sync().

# 27.6.3.2.3 Get area [streambuf.pub.get]

```
streamsize in_avail();
```

+   1 Returns: If a read position is available, returns egptr() - gptr(). Otherwise returns showmanyc() (27.6.3.4.3).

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

```
streamsize sgetn(char_type* s, streamsize n);
```

+   6 Returns: xsgetn(s, n).

# 27.6.3.2.4 Putback [streambuf.pub.pback]

```
int_type sputbackc(char_type c);
```

+   1 Returns: If the input sequence putback position is not available, or if traits::eq(c,gptr()[-1]) is false, returns pbackfail(traits::to_int_type(c)). Otherwise, decrements the next pointer for the input sequence and returns traits::to_int_type(*gptr()).

```
int_type sungetc();
```

+   2 Returns: If the input sequence putback position is not available, returns pbackfail(). Otherwise, decrements the next pointer for the input sequence and returns traits::to_int_type(*gptr()).

§ 27.6.3.2.4