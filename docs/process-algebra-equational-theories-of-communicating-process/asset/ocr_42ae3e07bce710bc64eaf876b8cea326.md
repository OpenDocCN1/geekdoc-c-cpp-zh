example. Consider the following simple program for computing the factorial of a value provided by the user of the program.

```
```
program factorial;
var n : Nat;
    fac : Nat;
begin
    read(n);
    fac := 1;
    while n <> 1 do fac := fac * n ; n := n-1 od;
    print(fac);
end.
```
```

The program is composed of some typical constructs offered by imperative programming languages.

The statement read(n) assigns a value provided by the user of the program to the variable n. To capture this in the process-algebraic semantics of the program, a choice quantification and a parameterized read action are needed to describe all possibilities of receiving an input value. The effect function codes that the received value is assigned to the program variable n. The effect on the value of program variables is again described in the effect function. For the while-loop, a recursion variable is used in combination with a conditional that decides whether the recursion should stop. This yields the following recursive specification:

```
```
Factorial = \sum_n read(n).init.1 .Loop .print(fac).1
Loop      = n > 1 :-: multiply(n).decrease.Loop
          + n = 1 :-: 1.
```
```

The effect function defines the effect of actions on the valuations of variables n and fac and is given as follows. For any $d \in \mathbf{N}$ and valuation $v \in \mathbb{N}^V$,

```
```
effect(read(d), v)(n) = d,
effect(read(d), v)(fac) = v(fac),
effect(init, v)(n) = v(n),
effect(init, v)(fac) = 1,
effect(print(d), v)(n) = v(n),
effect(print(d), v)(fac) = v(fac),
effect(multiply(d), v)(n) = v(n),
effect(multiply(d), v)(fac) = v(fac) \times d,
effect(decrease, v)(n) = v(n) - 1,
effect(decrease, v)(fac) = v(fac).
```
```