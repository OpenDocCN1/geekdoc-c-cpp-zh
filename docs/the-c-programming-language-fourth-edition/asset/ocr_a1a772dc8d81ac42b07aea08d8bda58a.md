Initialize c with elements from [b:e)

```
C c {b,e,a};
```

Initialize c with elements from [b:e); use allocator a .~C()

Destructor: destroy c's elements and release all resources

```
c2=c
```

Copy assignment: copy c's elements into c2

```
c2=move(c)
```

Move assignment: move c's elements into c2

```
c={elem}
```

Assign to c from initializer_list {elem}

```
c.assign(n,x)
```

Assign n copies of x; not for associative containers

```
c.assign(b,e)
```

Assign to c from [b:e)

```
c.assign({elem})
```

Assign to c from initializer_list {elem}

Additional constructors for associative containers are described in §31.4.3.

Note that an assignment does not copy or move allocators. A target container gets a new set of elements but retains its old container, which it uses to allocate space for the new elements (if any).

Allocators are described in §34.4.