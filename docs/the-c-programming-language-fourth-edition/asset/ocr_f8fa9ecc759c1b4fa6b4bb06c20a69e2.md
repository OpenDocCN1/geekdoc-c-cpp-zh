```
tuple t {p};
```

Construct from pair p

# Section 34.2.4.2

# tuple

985

# tuple<Types...> Members (continued) (§iso.20.4.2)

```
tuple t {allocator_arg_t,a,args};
```

Construct from args using the allocator a

```
tuple t {allocator_arg_t,t,a,2};
```

Construct from tuple t2, using the allocator a

```
tuple t {allocator_arg_t,a,p};
```

Construct from pair p, using the allocator a

```
t.~tuple()
```

Destructor: destroy each element

```
t=t2
```

Copy assignment of tuples

```
t=move(t2)
```

Move assignment of tuples

```
t=p
```

Copy assignment of pair p