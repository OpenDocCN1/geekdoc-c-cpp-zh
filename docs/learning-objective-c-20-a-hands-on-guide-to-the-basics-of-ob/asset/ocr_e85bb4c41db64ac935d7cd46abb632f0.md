```
-(void) setSlogan:(NSString*) slogan;
-(NSString*) slogan;
...
@end
```

You can then implement copyWithZone: for the SloganTeeShirt class, as shown in Listing 6.6.

# Listing 6.6 SloganTeeShirt copyWithZone:

```
1 - (id) copyWithZone:(NSZone*) zone
2 {
3 // This is a BUG because the superclass copyWithZone is
4 // incorrectly coded
5
6 id copiedSloganTeeShirt = [super copyWithZone: zone];
7 [copiedSloganTeeShirt setSlogan: [self slogan];
8 return copiedSloganTeeShirt;
9 }
```

However, there is a problem: when Line 6 is executed, it causes a crash with an unrecognized selector exception. The problem is with the TeeShirt implementation of copyWithZone: (refer to Listing 6.5). When [super copyWithZone: zone] is invoked in Line 6 of Listing 6.6, TeeShirt's copyWithZone: returns a TeeShirt object, not a SloganTeeShirt object.

When Line 6 is executed, the TeeShirt object held in copiedSloganTeeShirt is sent a setSlogan: message. Because TeeShirt doesn't implement a setSlogan: method, this line causes a crash.

The solution is to modify Listing 6.5 so that TeeShirt's copyWithZone: returns an object that is the same class as the receiver it was called with: If it is called with a TeeShirt object as the receiver, it returns a completed TeeShirt copy; if it is called with a SloganTeeShirt object as the receiver, it returns a SloganTeeShirt object with the superclass instance variables filled in.

The corrected version of TeeShirt's copyWithZone: is shown in Listing 6.7.

# Listing 6.7 TeeShirt copyWithZone: (Version 2)

```
1 - (id) copyWithZone:(NSZone*) zone
2 {
3 id copiedTeeShirt =
4 [{self class] allocWithZone: zone]
5 initWithShirtSize: [self shirtSize] color: [self shirtColor]];
6
7 return copiedTeeShirt;
8 }
```