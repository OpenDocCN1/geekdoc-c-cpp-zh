

### 10.3.2 $\pi$ Calculus Channels

Asynchronous $\pi$ calculus channels can be modeled in JoCaml as follows:

```
let new_pi_channel () =
  def send(x) & receive() = reply x to receive in
  send, receive ;;
```

For example, the $\pi$ calculus expression

```
(vc)(vd)(\tilde{c} || \tilde{c} | c(x).\tilde{d}(x + x) | d(y).\tilde{p}y)
```

can then be written in JoCaml as follows:

```
spawn begin
  let sc, rc = new_pi_channel () in
  let sd, rd = new_pi_channel () in
  sc(1) & sc(2) & (let x = rc() in sd(x+x)) &
  (let y = rd() in print_int y; 0)
end ;;
```

This code can print 2 or 4 depending on which process communicates first: $\tilde{c}1$ or $\tilde{c}2$.

Synchronous $\pi$ calculus channels can easily be modeled by making send synchronous:

```
let new_sync_pi_channel () =
  def send(x) & receive() = reply x to receive &
    reply to send
  in
  send, receive ;;
```

The $\pi$ calculus expression

```
(vc)(\tilde{c}a.P | c(x).Q)
```

can be modeled as follows:

```
spawn begin
  let sc, rc = new_sync_pi_channel () in
  (sc(1); print_string "Send 1 succeeded"; 0) &
  (let x = rc() in print_int x; print_string " received"; 0)
end ;;
```

### 10.3.3 Join Continuations and Concurrent Iterators

Barrier synchronization enables concurrent activities to be synchronized on finishing execution so that another new activity only happens after they are all finished. For example, two concurrent activities can be barrier-synchronized in JoCaml as follows:

```
def join1() & join2() = reply to join1 & reply to join2
in
spawn begin
  (print_string "*" ; join1() ; print_string "a" ; join1() ;
   print_string "*" ; 0) &
  (join2() ; print_string "b" ; join2() ; 0)
end ;;
```

The code when executed prints (ab) or (ba). However, neither a nor b will print until * has been printed, due to the first synchronization, and likewise * will not be printed until after both a and b have been printed, due to the second synchronization on channels join1 and join2.

Waiting for n concurrent events to complete can be coded as follows:

```
def count(n) & tick() = count(n-1)
   or count(0) & wait() = reply to wait
;;
```

In this code, tick is used to notify completion of an event, and wait is used to be notified of completion of all events. The code assumes that at most n ticks are ever sent, otherwise, the first join pattern (count(n) & tick()) could fire on the n+1th tick, preventing the second join pattern (count(0) & wait()) from ever being fired.

An example of using these channels follows:

```
let n = 9 in
def print_tick(i) = print_int i; tick()
in
print_string "(";
spawn begin
  count(n) &
  for int i = 1 to n do print_tick(i) done
end;
wait();
print_string ")";;
```

This example will print numbers 1..9 in arbitrary order, but properly enclosed by parentheses.

A generalization of waiting for n events is collecting the results from n concurrent events. The following higher-order code takes f as a function to combine the n results and y0 as the collection operation identity.

```
let create_collector f y0 n =
  def count(y,n) & collect(x) = count(f x y,n-1)
    or count(y,0) & wait() = reply y to wait in
  spawn count(y0,n) ;
  collect, wait ;;
```

For example, summing the first n numbers can be implemented as follows:

```
let n = 10
and add, total = create_collector (+) 0 n
in
spawn for i = 1 to n do add(i) done;
print_int (total()) ;;
```

The code prints 55.

Producing a list of squares in arbitrary order can be done as follows:

```
let n = 10
and square x = x*x
and digits = [1;2;3;4;5;6;7;8;9;10]
and iter f xs = list.iter (fun x -> spawn f(x)) xs
and squares xs =
  let add, total = create_collector
    (fun x xs -> x::xs) [] (List.length xs)
  in def add_square(x) = add(square(x)) in
  iter add_square xs;
  total ()
in
squares digits ;;
```

The code uses the asynchronous list iterator List.iter which takes an arbitrary function and a list, and calls the function on all the list elements, in this case, spawning n add_square processes, which themselves produce n add processes that get collected by the total channel created in the collector.

## 10.4 Common Examples

### 10.4.1 Reference Cell in JoCaml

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

### 10.4.2 Mutual Exclusion in JoCaml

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
let sg, sr = semaphore () in
spawn (sg(); loop(echo,"a",10); sr(); 0)
& (sg(); loop(echo,"b",10); sr(); 0)
```

Notice that loop is a higher-order function that takes a channel f, a string s and a number n, and sends n asynchronous messages over channel f with parameter s. The semaphore ensures that as and bs in the output are not intermixed.

### 10.4.3 Dining Philosophers in JoCaml

The famous dining philosopher example can be encoded in JoCaml as follows:²

```
def phil(i,l,r) =
def eat(i) = print_int i; print_string " eating..."; 0
and l() & r() = eat(i) & l() & r() in 0
and chopstick(c) = c()
in
spawn (phil(0,c0,c1) & phil(1,c1,c0) &
chopstick(c0) & chopstick(c1)) ;
```

It is possible to encode this example in a way that philosophers can deadlock, by explicitly picking up one chopstick at a time. The given encoding will not deadlock, since the join pattern matching is atomic: either both left and right chopsticks are picked, or none is.

### 10.4.4 Mobile Reference Cell in JoCaml

A mobile reference cell can be written in JoCaml as follows:

```
def cell initial_loc c0 =
let mobile_cell =
def content(c) & get() = content(c) & reply c to get
or content(_) & set(c) = content(c) & reply to set
and migrate(loc) = go loc & reply to migrate
in begin
go initial_loc;
content(c0); 0
end

reply get, set, migrate ;;
```

```
spawn begin
Join.Ns.register Join.Ns.here "cell"
(cell: Join.location 'a Join.chan);
Join.Site.listen (Unix.ADDR_INET
(Join.Site.get_local_addr(), 12345));
def x () & y () = reply to x in x;
0
end;;
```

The cell can be used as follows:

```
let cell =
(Join.Ns.lookup ns "cell" : Join.location 'a Join.chan) in
let loc user
do {
  let get,put,mig = cell user "world" in
  put("hello, " ^ get());
  print_string (get());
  mig(there);
  put("hello, new world");
  print_string (get());
  0
}
```

The cell will be created in the client's location, used, migrated to a new there location, and used in the new location.

## 10.5 Discussion and Further Reading

The JoCaml programming language (Fessant, 1998; Conchon and Fessant, 1999; Mandel and Maranget, 2008) is the result of studying how to create a practical implementation of the join calculus, while enjoying the benefits of functional programming, in particular, pattern matching, as well as existing libraries of Objective Caml (Leroy et al., 2008). JoCaml was created by Fabrice Le Fessant and Sylvain Conchon in 1998-1999 (Conchon and Fessant, 1999), and it has been further developed by Luc Maranget, Cédric Fournet, Alan Schmitt, Ma Qin, and Louis Mandel (Mandel and Maranget, 2008).

The operational semantics of JoCaml in chapter 10 has followed closely the structure of chapter 5 as well as the semantics of the distributed join calculus (Fournet et al., 1996). We have abstracted over many details in the full JoCaml language, some inherited from Objective Caml, including pattern matching, exceptions, modules, and types. We refer the reader to Mandel and Maranget (2008) for a more detailed explanation of the language capabilities and for more thorough examples.

