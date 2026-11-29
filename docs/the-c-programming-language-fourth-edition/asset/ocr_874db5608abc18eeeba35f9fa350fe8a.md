Seek from beginning of current file

# cur

Seek from current position

# end

Seek backward from end of current file

Classes derived from basic_ios format output and extract objects based on the information stored in their basic_io.

The ios_base operations can be summarized:

# basic_ios<C,Tr> (§iso.27.5.5)

```
basic_ios ios {p};
```

Construct ios given the stream buffer pointed to by p

```
ios.~basic_ios()
```

Destroy ios: release all of ios's resources

```
bool b {ios};
```

Conversion to bool: b is initialized to !ios.fail(); explicit b=!ios b=ios.fail()

st=ios.rdstate() st is the iostate of ios

```
ios.clear(st)
```

Set the iostate of ios to st

```
ios.clear()
```

Set the iostate of ios to good

```
ios.setstate(st)
```