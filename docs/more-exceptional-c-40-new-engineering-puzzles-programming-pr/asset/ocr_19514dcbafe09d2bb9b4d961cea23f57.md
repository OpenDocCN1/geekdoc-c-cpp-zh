```
StringBuf();
// start off empty
~StringBuf(); // delete the buffer
StringBuf( const StringBuf& other, size_t n = 0 );
// initialize to copy of other,
// and ensure len == n

void Reserve( size_t n ); // ensure len >= n

char* buf; // allocated buffer
size_t len; // length of buffer
size_t used; // # chars actually used
unsigned refs; // reference count

private:
// No copying...
StringBuf( const StringBuf& );
StringBuf& operator=( const StringBuf& );
};
```

```
class String
{
public:
String(); // start off empty
~String(); // decrement reference count
String( const String& ); // (delete buffer if refs==0)
// point at same buffer and
// increment reference count
void Append( char ); // append one character
size_t Length() const; // string length
char& operator[]( size_t ); // element access
const char operator[]( size_t ) const;
// ... etc. omitted

private:
void AboutToModify( size_t n, bool copy, bool unshareable = false );
// lazy copy, ensure len>=n
// and mark if unshareable
static size_t Unshareable;
StringBuf* data_; // ref-count flag for "unshareable"
};
```

```
StringBuf::StringBuf()
: buf(0), len(0), used(0), refs(1) { }

StringBuf::~StringBuf() { delete[] buf; }

StringBuf::StringBuf( const StringBuf& other, size_t n )
{
Reserve( max( other.len, n ) );
copy( other.buf, other.buf+other.used, buf );
used = other.used;
}
```