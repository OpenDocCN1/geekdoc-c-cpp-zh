Effects: Alters the stream position within one of the controlled sequences, if possible, to correspond to the stream position stored in sp (as described below).
— If (which & ios::in) != 0, positions the input sequence.
— If (which & ios::out) != 0, positions the output sequence.
— If the function positions neither sequence, the positioning operation fails.

For a sequence to be positioned, if its next pointer is a null pointer, the positioning operation fails. Otherwise, the function determines newoff from sp.offset():
— If newoff is an invalid stream position, has a negative value, or has a value greater than (seekhigh – seeklow), the positioning operation fails.
— Otherwise, the function adds newoff to the beginning pointer xbeg and stores the result in the next pointer xnext.

Returns: pos_type(newoff), constructed from the resultant offset newoff (of type off_type), that stores the resultant stream position, if possible. If the positioning operation fails, or if the constructed object cannot represent the resultant stream position, the return value is pos_type(off_type(-1)).

```
streambuf<char>* setbuf(char* s, streamsize n) override;
```

Effects: Implementation defined, except that setbuf(0, 0) has no effect.

# D.6.2 Class istream [depr.istream]

```
namespace std {
class istream : public basic_istream<char> {
public:
explicit istream(const char* s);
explicit istream(char* s);
istream(const char* s, streamsize n);
istream(char* s, streamsize n);
virtual ~istream();

streambuf* rdbuf() const;
char* str() const;
private:
streambuf sb; // exposition only
};
```

The class istream supports the reading of objects of class strstreambuf. It supplies a strstreambuf object to control the associated array object. For the sake of exposition, the maintained data is presented here as:
(1.1) — sb, the strstreambuf object.

# D.6.2.1 istream constructors [depr.istream.cons]

```
explicit istream(const char* s);
explicit istream(char* s);
```

Effects: Constructs an object of class istream, initializing the base class with istream(&sb) and initializing sb with strstreambuf(s,0). s shall designate the first element of an NTBS.

```
istream(const char* s, streamsize n);
istream(char* s, streamsize n);
```