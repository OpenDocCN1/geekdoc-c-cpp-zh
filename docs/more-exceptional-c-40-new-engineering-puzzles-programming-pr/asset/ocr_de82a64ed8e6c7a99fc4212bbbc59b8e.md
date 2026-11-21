in order to take a copy. But we don't need to worry about anyone else trying to change or Reserve() or otherwise alter/move the buffer.)

The default constructor needs no locks:

```
String::String() : data_(new StringBuf) {}
```

The destructor need only lock its interrogation and update of the refs count:

```
String::~String()
{
    bool bDelete = false;
    data_->m_Lock(); //--------------------------------
    if( data_->refs == Unshareable || --data_->refs < 1 )
    {
        bDelete = true;
    }
    data_->m_Unlock(); //--------------------------------
    if( bDelete )
    {
        delete data_;
    }
}
```

For the String copy constructor, note that we can assume the other String's data buffer won't be modified or moved during this operation, because it's the responsibility of the caller to serialize access to visible objects. We must still, however, serialize access to the reference count itself, as we did above:

```
String::String( const String& other )
{
    bool bSharedIt = false;
    other.data_->m_Lock(); //--------------------------------
    if( other.data_->refs == Unshareable )
    {
        bSharedIt = true;
        data_ = other.data_;
        ++data_->refs;
    }
    other.data_->m_Unlock(); //--------------------------------

    if( bSharedIt )
    {
        data_ = new StringBuf( *other.data_ );
    }
}
```

So making the String copy constructor safe wasn't very hard at all. This brings us to AboutToModify(), which turns out to be very similar. But notice that this sample code actually acquires the lock during the entire deep copy operation—really, the lock is strictly needed only when looking at the refs value and again when updating the refs value at the end. But let's go ahead and lock the whole operation instead of get-