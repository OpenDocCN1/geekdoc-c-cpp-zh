When a game controller object sets up the game, it allocates a RockStar instance and a Guitar instance, and passes the Guitar instance to the RockStar by invoking RockStar's setGuitar: method.The obvious way to code the setGuitar: method has a problem:

```
- (void) setGuitar:(Guitar *) newGuitar
{
    guitar = newGuitar; // WRONG
}
```

The game controller created the Guitar with an alloc.What happens if at some later time the controller balances its alloc with a release? The Guitar object's retain count goes to zero and it is deallocated.The RockStar is left holding a pointer to an invalid object.To prevent this from happening, the RockStar should send a retain message to guitar:

```
[guitar retain];
```

The retain message is the opposite of release.It increments the receiver's retain count.When the RockStar sends a retain message to guitar, the message raises the retain count of the object held in guitar to two.This prevents the object from being deallocated, even if the code that originally allocated this send it a release message.Listing 14.1 shows the final form of the setGuitar: method.

# Listing 14.1 setGuitar:

```
1 - (void) setGuitar:(Guitar*) newGuitar
2 {
3     if ( newGuitar != guitar )
4     {
5         [guitar release];
6
7         guitar = newGuitar;
8         [guitar retain];
9     }
10 }
```

The setGuitar: method must allow for the possibility that guitar already contains an object (perhaps the RockStar is switching guitars because the original one has been smashed on stage).The Guitar instance currently held in guitar received a retain message when it was stored; it must now receive a release message when it is being replaced.

In the preceding code:

+   - Line 5: The object currently held in guitar is released. If guitar is currently nil, this line is a no-op.
+   - Line 6: The new object is stored in guitar.