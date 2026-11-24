
(1) signature QUEUE =
(2) sig
(3) type 'a Queue
(4) val createq: 'a Queue
(5) val enqueue: 'a Queue * 'a -> 'a Queue
(6) val frontq: 'a Queue -> 'a
(7) val dequeue: 'a Queue -> 'a Queue
(8) val emptyq: 'a Queue -> bool
(9) end;

Figure 11.15 A QUEUE signature for a queue ADT in ML

Figure 11.16 shows a structure Queue1 that provides an implementation for the QUEUE signature. Using the QUEUE signature specification in the first line of this definition (after the colon but before the equal sign) restricts the public interface of this structure to only features mentioned in the signature, and it requires the structure to implement every feature in the signature in such a way that it has exactly the type specified in the signature. Line 1 of Figure 11.16, thus, defines the name Queue1 to have type structure, implementing the signature QUEUE. Lines 2 through 10 then provide the actual structure value, which is constructed by the struct ... end expression. This expression implements the Queue type in exactly the same way as in Figure 11.1, and the internal representation of the Queue as a list, including the constructor Q, is not accessible outside of the structure because it is not part of the QUEUE signature.

```
(1) structure Queue1: QUEUE =
(2) struct
(3) datatype 'a Queue = Q of 'a list
(4) val createq = Q [];
(5) fun enqueue(Q lis, elem) = Q (lis @ [elem]);
(6) fun frontq (Q lis) = hd lis;
(7) fun dequeue (Q lis) = Q (tl lis);
(8) fun emptyq (Q []) = true
(9) fun emptyq (Q (h::t)) = false;
(10) end;
```

Figure 11.16 An ML structure Queue1 implementing the QUEUE signature as an ordinary built-in list with wrapper

The structure Queue1 can be used in ML as follows:

```
- val q = Queue1.enqueue(Queue1.createq,3);
val q = Q [3] : int Queue1.Queue
- Queue1.frontq q;
val it = 3 : int
- val q1 = Queue1.dequeue q;
val q1 = Q [] : int Queue1.Queue
- Queue1.emptyq q1;
val it = true : bool
```

Note that the internal representation of Queue is not suppressed in the ML interpreter responses as it is with the abstype specification of Section 11.2. Also, all names in Queue1 must be qualified by the name of the structure, unlike the abstype specification. As with other languages, this qualification can be removed if desired; in ML the expression that does so is the open expression:

```
- open Queue1;
opening Queue1
datatype 'a Queue = ...
val createq : 'a Queue
val enqueue : 'a Queue * 'a -> 'a Queue
val frontq : 'a Queue -> 'a
val dequeue : 'a Queue -> 'a Queue
val emptyq : 'a Queue -> bool
```

The ML interpreter responds to the open expression by listing the signature that Queue1 implements. The features of Queue1 can now be used without qualification:

```
- val q = enqueue (createq,3);
val q = Q [3] : int Queue
- frontq q;
val it = 3 : int
- val q1 = dequeue q;
val q1 = Q [] : int Queue
- emptyq q1;
val it = true : bool
```

Figure 11.17 shows a second implementation of the QUEUE signature, this time using a user-defined linked list instead of the built-in ML list structure. In the definition of the Queue data type (lines 3 and 4), we have used two constructors: Createq and Enqueue. These constructors perform essentially the same operations as the functions createq and enqueue, so we have given them the same names (except for the uppercase first letter). With these names, the definitions of the functions frontq, dequeue, and emptyq look virtually identical to the equational axiomatic specification for the Queue ADT given in Section 11.1.

```
(1) structure Queue2: QUEUE =
(2) struct
(3) datatype 'a Queue = Createq
(4) | Enqueue of 'a Queue * 'a ;
(5) val createq = Createq;
(6) fun enqueue(q,elem) = Enqueue (q,elem);
(7) fun frontq (Enqueue(Createq,elem)) = elem
(8) | frontq (Enqueue(q,elem)) = frontq q;
(9) fun dequeue (Enqueue(Createq,elem)) = Createq
```

Figure 11.17 An ML structure Queue2 implementing the QUEUE signature as a user-defined linked list (continues)

(continued)

```
(10) | dequeue (Enqueue(q, elem))
(11) = Enqueue(dequeue q, elem);
(12) fun emptyq Createq = true | emptyq _ = false;
(13) end;
```

Figure 11.17 An ML structure Queue2 implementing the QUEUE signature as a user-defined linked list

The Queue2 structure of Figure 11.17 can be used exactly as the Queue1 structure of Figure 11.16:

```
- open Queue2;
opening Queue2
datatype 'a Queue = ...
val createq : 'a Queue
val enqueue : 'a Queue * 'a -> 'a Queue
val frontq : 'a Queue -> 'a
val dequeue : 'a Queue -> 'a Queue
val emptyq : 'a Queue -> bool
- val q = enqueue(createq,3);
val q = Enqueue(Createq,3) : int Queue
- val q = Enqueue (Createq,3) : int Queue
- frontq q;
val it = 3 : int
- val q1 = dequeue q;
val q1 = Createq : int Queue
- val q1 = Createq : int Queue
- emptyq q1;
val it = true : bool
```

ML signatures and structures satisfy most of the requirements of criteria 1 and 2 for abstract data types from this chapter's introduction. A signature collects a type and its associated operations in one place. The definitions do not depend on any implementation details. A structure collects the implementation details in one place and only exports the information contained in the associated signature. The main difficulty with the ML module mechanism from the point of view of abstract data types is that the client code must explicitly state the implementation that is to be used in terms of the module name: Code cannot be written to depend only on the signature, with the actual implementation structure to be supplied externally to the code. Thus, we cannot write:

```
val x = QUEUE.createq;
```

Instead, we must write:

```
val x = Queue1.createq;
```

or

```
val x = Queue2.createq;
```

The main reason for this is that the ML language has no explicit or implicit separate compilation mechanism (or other code aggregation mechanism), so there is no way to externally specify an implementation choice.8

## 11.6 Modules in Earlier Languages

Historically, modules and abstract data type mechanisms began with Simula67 and made significant progress in the 1970s through language design experiments at universities and research centers. Among the languages that have contributed significantly to module mechanisms in Ada, ML, and other languages, are the languages CLU, Euclid, Modula-2, Mesa, and Cedar. To indicate how module mechanisms have developed, we sketch briefly the approaches taken by Euclid, CLU, and Modula-2.

### 11.6.1 Euclid

In the Euclid programming language, modules are types, so a complex number module is declared as a type:

```
type ComplexNumbers = module
exports(Complex, add, subtract, multiply,
        divide, negate, makeComplex,
        realPart, imaginaryPart)
type Complex = record
var re, im: real
end Complex
procedure add (x,y: Complex, var z: Complex) =
begin
z.re := x.re + y.re
z.im := x.im + y.im
end add
procedure makeComplex
(x,y: real, var z:Complex) =
begin
z.re := x
z.im := y
makeComplex
...
end ComplexNumbers
```

To be able to declare complex numbers, however, we need an actual object of type ComplexNumbers—a module type in itself does not exist as an object. Thus, we must declare:

```
var C: ComplexNumbers
```

In fact, most ML systems have a compilation manager with separate compilation that can remove this problem, but such tools are not part of the language itself.

and then we can declare:

```
var z,w: C.Complex
```

and use the operations of C:

```
C.makeComplex(1.0,1.0,z)
C.Add(z,z,w)
```

Note that this implies that there could be two different variables of type ComplexNumbers declared and, thus, two different sets of complex numbers:

```
var C1,C2: ComplexNumbers
var x: C1.Complex
var y: C2.Complex

C1.makeComplex(1.0,0.0,x)
C2.makeComplex(0.0,1.0,y)
(* x and y cannot be added together *)
```

When module types are used in a declaration, this creates a variable of the module type, or instantiates the module. In Euclid, two different instantiations of ComplexNumbers can, therefore, exist simultaneously. This is not true in languages such as Ada or ML, where modules are objects instead of types, with a single instantiation of each. (The Ada generic package can, of course, have several different instantiations, even of the same type; see the discussion in Section 11.4 and Chapter 9.)

### 11.6.2 CLU

In CLU, modules are defined using the cluster mechanism. In the case of complex numbers, the data type Complex can be defined directly as a cluster:

```
Complex = cluster is add, multiply,...,
    makeComplex: realPart, imaginaryPart
    rep = struct [re: real, im: real]
    add = proc (x,y: cvt ) returns (cvt)
        return
        (rep{re: x.re+y.re, im: x.im+y.im})
    end add
    ...
    makeComplex = proc (x,y: real) returns (cvt)
        return (rep{re:x, im:y})
    end makeComplex
```
