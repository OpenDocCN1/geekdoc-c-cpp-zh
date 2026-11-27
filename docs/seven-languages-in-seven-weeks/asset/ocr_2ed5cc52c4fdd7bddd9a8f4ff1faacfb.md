Now, that's interesting! true, false, and nil are singletons. Cloning them just returns the singleton value. You can do the same pretty easily. Create your own singleton like this:

```
Io> Highlander := Object clone
==> Highlander_0x378920:
type = "Highlander"
```

```
Io> Highlander clone := Highlander
==> Highlander_0x378920:
clone = Highlander_0x378920
type = "Highlander"
```

We've simply redefined the clone method to return Highlander, rather than letting Io forward requests up the tree, eventually getting to Object. Now, when you use Highlander, you'll get this behavior:

```
Io> Highlander clone
==> Highlander_0x378920:
clone = Highlander_0x378920
type = "Highlander"
```

```
Io> fred := Highlander clone
==> Highlander_0x378920:
clone = Highlander_0x378920
type = "Highlander"
```

```
Io> mike := Highlander clone
==> Highlander_0x378920:
clone = Highlander_0x378920
type = "Highlander"
```

```
Io> fred == mike
==> true
```

Two clones are equal. That's not generally true:

```
Io> one := Object clone
==> Object_0x356d00:
```

```
Io> two := Object clone
==> Object_0x31eb60:
```

```
Io> one == two
==> false
```

Now, there can be only one Highlander. Sometimes, Io can trip you up. This solution is simple and elegant, if a little unexpected. We've blasted through a lot of information, but you know enough to do some pretty radical things, such as changing an object's clone method to make a singleton.