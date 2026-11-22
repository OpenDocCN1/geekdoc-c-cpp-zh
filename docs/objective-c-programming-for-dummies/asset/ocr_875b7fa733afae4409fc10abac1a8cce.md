```
// make sure we release it
[userFavoriteUrl release];
}
// second, make sure we keep the new one
userFavoriteUrl = favoriteUrl;
if (nil != lastModified)
{
    // make sure we release any previous NSDate
    [lastModified release];
}
// finally, set lastModified to be now
lastModified = [[NSDate date] retain];
}
- (NSString *) getFavoriteUrl;
{
    return (userFavoriteUrl);
}
- (NSDate *) getDateLastModified;
{
    return (lastModified);
}
- (void) dealloc
{
    // if we have a favorite,
    // release it
    if (nil != userFavoriteUrl)
    {
        [userFavoriteUrl release];
    }
    // if we're keeping a lastModified
    // release it
    if (nil != lastModified)
    {
        [lastModified release];
    }
    // release the array and it will
    // release all its contents
    [userUrls release];
    // tell our superclass to dealloc
    [super dealloc];
}
@end
```