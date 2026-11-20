> > **Note**
> > Don't forget to remove the NSZombieEnabled variable before you ship your program or
> > put it into production.

# # Retain Cycles

There is one other potential problem with retain counting. It occurs if you create two or more objects that mutually retain each other. Suppose that the rock and roll game has a Band object. The RockStar has an instance variable band that retains the RockStar’s Band, as shown in Listing 14.3.

Listing 14.3 RockStar.h

```
@interface RockStar : NSObject
{
 Band *band;
 ...
}
@property (nonatomic, retain) Band* band;
 ...
@end
```

The RockStar releases the object held in band in its dealloc method as shown in Listing 14.4.

Listing 14.4 RockStar.m

```
@implementation RockStar
@synthesize band;
...
- (void) dealloc
{
 [band release];
 ...
 [super dealloc];
}
@end
```