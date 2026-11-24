# 10.4 Common Examples

# 10.4.1 Reference Cell in JoCaml

A reference cell in JoCaml can be written as follows:

```
let cell c0 =
  def content(c) & get() = reply c0 to get
  or content(_) & set(c) = reply c to set in
    spawn content(c0) ;
  (get, set) ;;
```

The JoCaml cell client code can be written as follows:

```
let cg, cs = cell 0 ;;

print_int (cg()) ;;
cs(5) ;;
print_int (cg()) ;;
```

The style of putting together all the methods to access an encapsulated data structure, is reminiscent of object-based programming. Here, the content channel is encapsulated, and the get and set methods are returned as a tuple.

# 10.4.2 Mutual Exclusion in JoCaml

You can define a semaphore in JoCaml to ensure that only one process is accessing a resource at a given point in time, as follows:

```
let semaphore () =
  def sem() & get() = reply to get
  and release() = sem() & reply to release
  in spawn sem() ;
  (get, release) ;;
```

Notice that we can use the and operator since channels defined in the first pattern (sem and get) are disjoint with the channel defined in the second pattern (release).

Two processes that mutually exclude each other during some critical code sections can be encoded as follows:

```
let loop (f, s, n) =
  for i = 1 to n do f(s) done
  and echo (s) = print_string s; 0
  in
```