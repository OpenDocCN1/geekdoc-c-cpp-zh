```
{ copy( other.buf_, other.buf_ + used_, buf_ ); }
```

I've chosen to implement an additional Reserve() helper function for code clarity because it will be needed by other mutators besides Append(). Reserve() ensures that our internal buffer is at least n bytes long, and allocates additional space using an exponential-growth strategy:

```
void String::Reserve( size_t n )
{
if( len_ < n )
{
size_t newlen = max( len_ * 1.5, n );
char* newbuf = new char[ newlen ];
copy( buf_, buf_ + used_, newbuf );
delete[] buf_; // now all the real work is
buf_ = newbuf; // done, so take ownership
len_ = newlen;
}
}
```

Finally, Append() just makes sure there's enough space, then tacks on the new character:

```
void String::Append( char c )
{
Reserve( used_ + 1 );
buf_[used_++] = c;
}
```

# Aside: What's the Best Buffer Growth Strategy?

When a String object runs out of room in its currently allocated buffer, it needs to allocate a larger one. The key question is: How big should the new buffer be? Note that the question is important because the analysis we're about to do holds for other structures and containers that use allocated buffers, such as a standard vector.

There are several popular buffer growth strategies. I'll note each strategy's complexity in terms of the number of allocations required, and the average number of times a given character must be copied, for a string of eventual length N.

+   a) Exact growth. In this strategy, the new buffer is made exactly as large as required by the current operation. For example, appending one character and then appending another will force two allocations. First, a new buffer is allocated, with space