```
}
-(void) list
{
    NSLog (@"=========== Contents of: %@ ===========", bookName);
    for ( AddressCard *theCard in book )
        NSLog (@"%*20s %-32@", [theCard.name UTF8String],
               [theCard.email UTF8String]);
    NSLog (@"=========================================");
}
// lookup address card by name – assumes an exact match
-(AddressCard *) lookup: (NSString *) theName
{
    for ( AddressCard *nextCard in book )
        if ( [nextCard.name caseInsensitiveCompare: theName] == NSOrderedSame )
            return nextCard;
    return nil;
}
-(void) dealloc
{
    [bookName release];
    [book release];
    [super dealloc];
}
-(void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject:bookName forKey: @"AddressBookBookName"];
    [encodes encodeObject:book forKey: @"AddressBookBook"];
}
-(id) initWithCoder: (NSCoder *) decoder
{
    bookName = [[decoder decodeObjectForKey: @"AddressBookBookName"] retain];
    book = [[decoder decodeObjectForKey: @"AddressBookBook"] retain];
    return self;
}
```