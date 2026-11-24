(continued)

```
end q;
begin -- p
    ...
end p;
begin -- ex
    ...
end ex;
```

to access x from inside q requires following the access link in the activation record of q to its defining environment, which is activation record of p, and then following the access link of p to the global environment. This process is called **access chaining**, and the number of access links that must be followed corresponds to the difference in nesting levels, or **nesting depth**, between the accessing environment and the defining environment of the variable being accessed.

With this organization of the environment, the closure of a procedure—the code for the procedure, together with a mechanism for resolving nonlocal references—becomes significantly more complex, since every time a procedure is called, the defining environment of that procedure must be included as part of the activation record. Thus, a function or procedure in a language like Ada or Pascal must be represented not just by a pointer to a code for the procedure but also by a closure consisting of a pair of pointers. The first of these is a code or instruction pointer, which we denote by ip. The second one is the access link, or environment pointer of its defining environment, which we denote by ep. We write this closure as <ep, ip>, and we use it as the representation of procedures in the following discussion.

We finish this section with an example of an Ada program with nested procedures and a diagram of its environment at one point during execution (Figures 10.15 and 10.16). Note in the diagram of Figure 10.16 that the nested procedure show has two different closures, each corresponding to the two different activations of p in which show is defined.

```
(1) with Text_IO; use Text_IO;
(2) with Ada.Integer_Text_IO;
(3) use Ada.Integer_Text_IO;

(4) procedure Lastex is

(5) procedure p(n: integer) is

(6) procedure show is
(7) begin
(8) if n > 0 then p(n - 1);

(9) end if;

(10) put(n);
(11) new_Line;
(12) end show;
```

Figure 10.15 An Ada program with nested procedures (continues)