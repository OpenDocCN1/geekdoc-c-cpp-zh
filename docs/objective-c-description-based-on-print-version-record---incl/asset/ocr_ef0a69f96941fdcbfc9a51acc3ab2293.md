```
-(void) setFirst: (NSString*) first
{
    [first retain];
    [firstName release];
    firstName = first;
}

-(void) setlast: (NSString*) last
{
    [last retain];
    [lastName release];
    lastName = last;
}

-(void) print
{
    printf("Your friend's name is %s %s",
           [firstName cString], [lastName
           cString]);
}
@end
```

Listing 10.16 continued

+   2. Add the code to store the friend's first and last names in the Friend object as NSString objects (Listing 10.16).
+   3. Save friends.m.