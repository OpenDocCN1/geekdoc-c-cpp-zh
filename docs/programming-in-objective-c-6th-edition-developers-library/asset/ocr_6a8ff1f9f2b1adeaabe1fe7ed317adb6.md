```
```objectivec
- (id) copyWithZone: (NSZone *) zone
{
    id newCard = [[self class] allocWithZone: zone] init];
    [newCard assignName: name andEmail: email];
    return newCard;
}
- (void) assignName: (NSString *) theName andEmail: (NSString *) theEmail
{
    name = theName;
    email = theEmail;
}
- (void) encodeWithCoder: (NSCoder *) encoder
{
    [encoder encodeObject: name forKey: @"AddressCardName"];
    [encoder encodeObject: email forKey: @"AddressCardEmail"];
}
- (id) initWithCoder: (NSCoder *) decoder
{
    name = [decoder decodeObjectForKey: @"AddressCardName"];
    email = [decoder decodeObjectForKey: @"AddressCardEmail"];
    return self;
}
@end
```
```