
## SOLUTION

First, let's consider StringBuf. Note that the default memberwise copying and assignment don't make sense for StringBufs, so both operations are suppressed (declared as private and not defined).

Optimized::StringBuf now does part of the work that the Original::String did for you. StringBuf's default construction and destruction are just what you'd expect:

```cpp
namespace Optimized
{
StringBuf::StringBuf()
: buf(0), len(0), used(0), refs(1) { }

StringBuf::~StringBuf() { delete[] buf; }
}
```

Reserve() too is familiar from our Original::String:

```cpp
void StringBuf::Reserve( size_t n )
{
    if( len < n )
    {
        size_t newlen = max( len * 1.5, n );
        char* newbuf = new char[ newlen ];
        copy( buf, buf+used, newbuf );

        delete[] buf; // now all the real work is
        buf = newbuf; // done, so take ownership
        len = newlen;
    }
}
```

That's it for StringBuf.

Next, consider String itself. The default constructor is easy to implement:

```cpp
String::String() : data_(new StringBuf) { }
```

In the destructor, we have to remember to manage the reference count because there might be other String objects sharing the same StringBuf representation. If other Strings are still using the StringBuf, we leave it alone and just go away after decrementing the usage count to note that we don't care about it anymore. But if we're the last client of the StringBuf, we clean it up:

```cpp
String::~String()
{
    if( --data_->refs < 1 ) // last one out ...
    {
        delete data_; // ... turns off the lights
    }
}
```

The only other place we have to change the reference count is in the copy constructor, which we'll write to implement the lazy copy semantics by simply pointing at the other String's existing StringBuf and bumping the count to record our presence. This is a "shallow" copy. We will only split off the shared representation (that is, make a deep copy) if we discover that we need to modify one of the strings that share this buffer.

```cpp
String::String( const String& other )
    : data_(other.data_)
{
    ++data_->refs;
}
```

I've chosen to implement an additional AboutToModify() helper function for code clarity, because it will be needed by other mutators besides Append(). AboutToModify() ensures that we have an unshared copy of the internal buffer--it lazily performs the deep copy if it has not already been performed. For convenience, AboutToModify() also takes a minimum buffer size hint so that we won't needlessly take our own copy of a full string only to turn around and immediately perform a second allocation to get more space.

```cpp
void String::AboutToModify( size_t n )
{
    if( data_->refs > 1 )
    {
        auto_ptr<StringBuf> newdata( new StringBuf );
        newdata->Reserve( max( data_->len, n ) );
        copy( data_->buf, data_->buf+data_->used, newdata->buf );
        newdata->used = data_->used;

        --data_->refs;
        data_ = newdata.release(); // now all the real work is
    } // done, so take ownership
    else
    {
        data_->Reserve( n );
    }
}
```

Now that all the other machinery is in place, Append() is simple. As before, it just declares that it's about to modify the string, thereby ensuring both that the physical string buffer is unshared and that it's big enough to hold an additional character. Then it goes ahead and makes the change:

```cpp
void String::Append( char c ) {
    AboutToModify( data_->used+1 );
    data_->buf[data_->used++] = c;
}
```

That's all there is to it. In our next step, we'll make the interface just a little richer and see what happens.

## Item 15: Lazy Optimization, Part 3:
### ITERATORS AND REFERENCES
### DIFFICULTY: 6

In the third part of this miniseries, we examine the effect of references and iterators into a copy-on-write string. Can you spot the issues?

Consider the copy-on-write Optimized::String class from Item 14, but with two new functions: Length() and operator[]().

```cpp
namespace Optimized
{
    class StringBuf
    {
    public:
        StringBuf();          // start off empty
        ~StringBuf();         // delete the buffer
        void Reserve( size_t n ); // ensure len >= n

        char*   buf;          // allocated buffer
        size_t  len;          // length of buffer
        size_t  used;         // # chars actually used
        unsigned refs;        // reference count

    private:
        // No copying...
        //
        StringBuf( const StringBuf& );
        StringBuf& operator=( const StringBuf& );
    };
    class String
    {
    public:
        String();             // start off empty
        ~String();              // decrement reference count
                               // (delete buffer if refs==0)
        String( const String & ); // point to same buffer and
                               // increment reference count
        void Append( char );   // append one character
                               // append one character
        size_t Length() const; // string length

        char& operator[](size_t); // element access
        const char operator[](size_t) const;

        // ... operator=() etc. omitted ...

    private:
       void AboutToModify( size_t n );
       StringBuf* data_;    // lazy copy, ensure len==n
    };
}
```

This allows code such as the following:

```cpp
if ( s.Length() > 0 )
{
   cout << s[0];
   s[0] = 'a';
}
```

Implement the new members of Optimized::String. Do any of the other members need to be changed because of the new member functions? Explain.

## SOLUTION

Consider the copy-on-write Optimized::String class from Item 14, but with two new functions: Length() and operator[]().

The point of this Item is to demonstrate why adding functionality like operator[] changes Optimized::String's semantics enough to affect other parts of the class. But first things first:

Implement the new members of Optimized::String.

The Length() function is simple:

```cpp
namespace Optimized
{
   size_t String::Length() const
   {
      return data_->used;
   }
}
```

There's more to operator[], however, than meets the casual eye. In the following, what I want you to notice is that what operator[] does (the non-const version returns a reference into the string) is really no different from what begin() and end() do for standard strings (they return iterators that “point into” the string). Any copy-on-write implementation of std::basic_string will run into the same considerations that we do below.

### Writing operator[] for Shareable Strings

Here's a naïve first attempt:

```cpp
// BAD: Naïve attempt #1 at operator[]
//
char& String::operator[]( size_t n )
{
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{
    return data_->buf[n];
}
```

This isn't good enough by a long shot. Consider:

```cpp
// Example 15-1: Why attempt #1 doesn't work
//
void f( const Optimized::String& s )
{
    Optimized::String s2( s ); // take a copy of the string
    s2[0] = 'x';               // oops: also modifies s!
}
```

You might be thinking that the programmer of Example 15-1 could be a little unhappy about this side effect. You would be right. After all, not only is he changing two strings at once when he only meant to change one, but that other invisibly changed string was actually supposed to be const! Now the poor author of f() has been turned into something of a liar in that he ended up by inadvertently changing something he promised would be const. But he didn't mean to lie, for there's not the slightest bit of casting or other subversion/perversion going on here. That things went badly wrong anyway is just not a good scene, except perhaps to a few strange people who also enjoy watching car wrecks.

So let's go back to String::operator[]() and try again. At the very least, we'd better make sure the string isn't shared, or else the caller might inadvertently be modifying what looks to him like two unrelated Strings. “Aha,” thinks the once-naïve programmer, "I'll call AboutToModify() to ensure I'm using an unshared representation." And so he does the following:

```cpp
// BAD: Inadequate attempt #2 at operator[]
//
char& String::operator[]( size_t n )
{
    AboutToModify( data_->len );
    return data_->buf[n];
}

const char String::operator[]( size_t n ) const
{   // no need to check sharing status this time
    return data_->buf[n];
}
```

This looks good, but it's still not enough. The problem is that we only need to rearrange the Example 15-1 problem code slightly to get back into the same situation as before:

```cpp
// Example 15-2: Why attempt #2 doesn't work either
//
void f( Optimized::String& s )
{
    char& rc = s[0];   // take a reference to the first char
    Optimized::String s2( s );   // take a copy of the string
    rc = 'x';   // oops: also modifies s2!
}
```

You might be thinking that the poor programmer of Example 15-2 could be a little perturbed about this surprise, too. You would again be right, but as of this writing certain popular implementations of basic_string have precisely this copy-on-write-related bug.

The problem is that the reference was taken while the original string was unshared, but then the string became shared and the single update through the reference modified both String objects' visible state.

### Key Notion: An “Unshareable” String

When the non-const operator[]() is called, besides taking an unshared copy of the StringBuf, we also need to mark the string “unshareable” just in case the user remembers the reference (and later tries to use it).

Now, marking the string “unshareable for all time” will work, but that’s actually a little excessive. It turns out that all we really need to do is mark the string “unshareable for a while.” To see what I mean, consider that it’s already true that references
