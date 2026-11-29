The rotate(), random_shuffle(), and partition() algorithms provide systematic ways of moving elements around in a sequence:

# rotate() (§iso.25.3.11)

```
p=rotate(b,m,e)
```

Left-rotate elements: treat [b:e) as a circle
with the first element right after the last;

```
move *(b+i) to *(((b+(i+(e-m))%(e-b));
```

note: *b moves to *m; p=b+(e-m)

```
p=rotate_copy(b,m,e ,out)
```

Copy [b:e) into a rotated sequence [out:p)

```
ptg10564057
```

The movement of elements done by rotate() (and by the shuffle and
partition algorithms) is done using swap().

# random_shuffle() (§iso.25.3.12)

```
random_shuffle(b,e)
```

Shuffle elements of [b:e), using
the default random number generator

```
random_shuffle(b,e,f)
```

Shuffle elements of [b:e), using
the random number generator f

```
shuffle(b,e,f)
```