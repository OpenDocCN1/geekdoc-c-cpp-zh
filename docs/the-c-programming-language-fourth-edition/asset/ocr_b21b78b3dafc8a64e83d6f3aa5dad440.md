An ios_base also allows the programmer to set an iostream’s locale (Chapter 39): ios_base locale Operations (§iso.27.5.3.3)

```
loc2=ios.imbu(loc)
```

Set ios’s locale to loc; loc2 is the old value of the locale loc=ios.getloc()

loc is ios’s locale

# 38.4.5.2 Standard Manipulators

The standard library provides manipulators corresponding to the various format states and state changes. The standard manipulators are defined in <ios> , <istream> , <ostream> , and <iomanip> (for manipulators that take arguments):

# I/O Manipulators from <ios> (§iso.27.5.6, §iso.27.7.4) (continues) ptg10564057

```
s<<boolalpha
```

Use symbolic representation of true and false (input and output)

```
s<<noboolalpha s.unsetf(ios_base::boolalpha)
```

```
s<<showbase
```

On output prefix octal numbers by 0

and hexadecimal numbers by 0x

```
s<<noshowbase s.unsetf(ios_base::showbase)
```

```
s<<showpoint
```

Always show decimal point

```
s<<noshowpoint s.unsetf(ios_base::showpoint)
```

```
s<<showpos
```