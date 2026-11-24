Regarding mobility, JoCaml introduces the notion of *locations* that encapsulate a set of definitions and running processes.¹ Locations have a name that can be communicated in messages, registered in the name server, and used as arguments to primitives that dynamically control how they are related.

For example, a location containing a *square* definition can be written as follows:

```
let loc this_location
def square (x) = reply x*x
do
  print_int (square 2);
  0
);
```

This location can be registered in the name server as follows:

```
spawn begin
  Join.Ns.register "sq_location"
    (this_location: Join.location);
  Join.Site.listen (Unix.ADDR_INET
    (Join.Site.get_local_addr(), 12345));
  def x () & y () = reply to x in x;
  0
end;;
```

Distributed computations are organized as trees of nested locations. Processes and distributions are attached to a location and once the location is created, no new bindings and processes may be made in the location from outside the location. Mobility is modeled as the movement of a location from one enclosing location to another. Similarly to mobile ambients (see chapter 6), location movement is *subjective*, that is, triggered by a process inside the location to be moved.

For example, a mobile agent that goes to the site where the square definition is located, can be written as follows:

```
let loc mobile
do
  let sq_loc =
    (Join.Ns.lookup ns "sq_location" : Join.location) in
  go sq_loc;
  let sqr = (Join.Ns.lookup ns "square" : int -> int) in
  print_int (sqr 2);
)
```