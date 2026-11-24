```
```objective-c
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"]
                     retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}

// Method for NSCopying protocol

-(id) copyWithZone: (NSZone *) zone
{
    id newBook = [[self class] allocWithZone: zone];

    [newBook initWithName: bookName];

    // The following will do a shallow copy of the address book

    [newBook setBook: book];

    return newBook;
}
@end
```
```