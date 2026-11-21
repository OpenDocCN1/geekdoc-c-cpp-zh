There's more to operator[], however, than meets the casual eye. In the following, what I want you to notice is that what operator[] does (the non-const version returns a reference into the string) is really no different from what begin() and end() do for standard strings (they return iterators that “point into” the string). Any copy-on-write implementation of std::basic_string will run into the same considerations that we do below.

# Writing operator[] for Shareable Strings

Here's a naïve first attempt:

```
// BAD: Naïve attempt #1 at operator[]
//
char& String::operator[]( size_t n )
{
    return data->buf[n];
}
```

```
const char String::operator[]( size_t n ) const
{
    return data->buf[n];
}
```

This isn't good enough by a long shot. Consider:

```
// Example 15-1: Why attempt #1 doesn't work
//
void f( const Optimized::String& s )
{
    Optimized::String s2( s ); // take a copy of the string
    s2[0] = 'x';               // oops: also modifies s!
}
```

You might be thinking that the programmer of Example 15-1 could be a little unhappy about this side effect. You would be right. After all, not only is he changing two strings at once when he only meant to change one, but that other invisibly changed string was actually supposed to be const! Now the poor author of f() has been turned into something of a liar in that he ended up by inadvertently changing something he promised would be const. But he didn't mean to lie, for there's not the slightest bit of casting or other subversion/perversion going on here. That things went badly wrong anyway is just not a good scene, except perhaps to a few strange people who also enjoy watching car wrecks.

So let's go back to String::operator[]() and try again. At the very least, we'd better make sure the string isn't shared, or else the caller might inadvertently be modifying what looks to him like two unrelated Strings. “Aha,” thinks the once-naïve