
begin
  var y:= 0;
  var x:=1;
  proc f(var x) is
  begin
    var z:= x-1;
    y:= y*x;
    if x > 1 then
      call f(z)
    else
      skip
    end
  y:=4;
  call f (y);
  z:= y
end

## Figure 7.1 A Bump statement with recursive calls

Fortunately, the solution is simple: we add a binding for p to env'_p such that p is associated with the information needed to call the correct version of p. This is captured in [CALL-R-RECBSS] in Table 7.3.

### Problem 7.2 (Important)
Again consider the statement found in Figure 7.1 and let env_V and env_P be empty environments but now assume that the transition rule for procedure calls is [CALL-R-RECBSS]. Try to build a derivation tree for the transition env_V, env_P |- <S1, sto> -> sto'.

Again, proceed as far as the part of the construction that reaches the first call of f within the body of f.

Here it is important to note that because we insist on static scope rules for procedures we need to modify the rule for procedure calls. If we had chosen dynamic scope rules for procedures, no modification would be necessary. All calls of p within the body of p would automatically become recursive calls.

### A moment's thought 7.3
Why are calls of p within the body of p always recursive when we assume dynamic scope rules for procedures?

[CALL-R-RECBSS]
\(\frac{env_v'[x \mapsto l][next \mapsto l'], env_v'p \vdash \langle S, sto \rangle \to sto'}{env_v, env_p \vdash \langle call \, p(y), sto \rangle \to sto'}\)
where \(env_p = (S, x, env_v', env_v'p), env_v \, y = l\)
and \(l' = env_v \, next\)
and \(env_v'p = env_v \, p[+\mapsto (S, x, env_v', env_v'p)]\)

Table 7.3 Revised transition rule for procedure calls that allow recursive calls

## 7.4 Call-by-value

Another well-known parameter mechanism is call-by-value. Here, the syntax of Bump becomes

```
S ::= x := a | skip | S_1; S_2 | if b then S_1 else S_2 |
    while b do S | begin D_V D_P S end | call p(a)
D_V ::= var x := a; D_V | \epsilon
D_P ::= proc p(x) is S; D_P | \epsilon
```

The actual parameter is now an arithmetic expression a. The formal parameter x is then considered a local variable in the body of the procedure, and in a procedure call call p(a), the initial value of x is the value of the actual parameter a.

Consider as an example the procedure proc p(x) is x := x + 1 and the subsequent call call p(y + 2). Here, we must first find the value of y + 2; this value then becomes the initial value of x in the execution of the body of p.

The semantics of procedure declarations is identical to that used for call-by-reference. Again, the only change to the total semantics is that the rule for procedure call is modified.

Table 7.4 contains both versions of the rule – one for which no calls of p can be recursive and another, for which all calls of p within p become recursive.

The side conditions are common to both rules. From a lookup in env_p we discover that p is bound to (S, x, env_v', env_v'p). First, we must evaluate the actual parameter a to obtain the value v. Next, we find the next available location, l. This location will then be assigned to the formal parameter x. In the location l we now place the value v. Please notice that since we here update next, we do not need to further modify next in the way that was necessary for the versions of the call rule that we have considered earlier. Finally, we can execute the procedure body S using the bindings known at declaration time.

### Problem 7.4
The transition rules in Table 7.4 express that we consider the formal parameter as a local variable. It is therefore possible to assign new values to the formal parameter within the body of the procedure. How can we change our model of program states to give a semantics to the version of call-by-value where there the formal parameter is considered an immutable local constant? What would the resulting operational semantics look like? Hint: First find out how to introduce declared constants into the Bump language.

### Problem 7.5
The parameter mechanism call-by-value-result lies between call-by-value and call-by-reference. Here, a new location is allocated to the formal parameter (as is the case for call-by-value) and the content of the cell is initialized to hold the value of the actual parameter. However, upon completion of the procedure call, the location of the actual parameter is then updated to hold the final value found in the location of the formal parameter (as is the case for call-by-reference). Describe a transition rule for procedure calls for this parameter mechanism. Hint: First, you will need to agree on the syntax for parameter mechanism. What can the actual parameter be?

### Problem 7.6
In Bump procedures are not mutually recursive (why not?). Modify the big-step semantics of Bump such that mutual recursion becomes possible. Illustrate our idea with a suitable example. Hint: It is a good idea to define an extension of the environment update notation that allows you to express that the bindings of several procedures can be updated simultaneously.

## 7.5 Call-by-name

The ALGOL 60 language (see also Section 1.2.1) has a lot to answer for. It was a clear improvement over FORTRAN, which was the dominant programming language at the time. Moreover, ALGOL 60 was the first programming language whose syntax was defined by a context-free grammar. Backus-Naur Form (BNF) is named after John Backus and Peter Naur, the editors of the ALGOL 60 report (Backus and Naur, 1963). Various successor languages – including Algol W, Algol 68, Pascal, Modula and most recently Oberon – are all based directly on ideas from ALGOL 60, and several other languages are heavily inspired by features of the ALGOL family.

[CALL-V-BSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

[CALL-V-RECBSS]
\(\frac{envv'_v [x \mapsto l][next \mapsto new l], env'_p[p \mapsto (S, x, envv', envp')] \vdash \langle S, sto[l \mapsto v] \rangle \to sto'}{envv, envp \vdash \langle call\ p(a), sto \rangle \to sto'}\)
where \(envp\ p = (S, x, envv', envp'), envv, sto \vdash a \to_a v\) and \(l = envv\ next\)

Table 7.4 Transition rules for procedure calls using call-by-value

ALGOL 60 has two parameter mechanisms, call-by-value and call-by-name. In this section we consider call-by-name and derive its formal description as a structural operational semantics along the lines of what we have seen so far.

### 7.5.1 The informal description of call-by-name

At the time of the ALGOL 60 report, the authors did not have access to the methods of formal semantics. As we saw in Chapter 1, denotational semantics only arrived on the scene in the late 1960s and structural operational semantics was almost two decades away. Consequently, the ALGOL 60 report had to resort to using English. Below is what Naur and his colleagues gave as their semantics of call-by-name:

The effect of [a procedure invocation] will be equivalent to the effect of performing the following operations on the program at the time of execution of the procedure [invocation]: Any formal [name parameter identifier] is replaced, throughout the procedure body, by the corresponding actual parameter, after enclosing the latter in parentheses if it is an expression but not [an expression occurring on the left-hand side on an assignment]. Possible conflicts between identifiers inserted through this process and other identifiers already present within the procedure body will be avoided by suitable systematic changes of the formal or local identifiers involved. Finally, the procedure body, modified as above, is inserted in place of the procedure [invocation] and executed. If the procedure is called from a place outside the scope of any [free] identifier of the procedure body, the conflicts between the identifiers inserted through this process of body replacement and the identifiers whose declarations are valid at the place of the procedure statement will be avoided through suitable systematic changes of the latter identifiers. (Backus and Naur, 1963)

Confused? Let us introduce call-by-name into Bump and give a structural operational semantics of this relic of the 1960s in such a way that we follow the requirements of the ALGOL 60 report.

Our abstract syntax is now

```
S ::= x := a | skip | S1; S2 | if b then S1 else S2 |
    while b do S | begin Dv Dp S end | call p(a)

Dv ::= var x := a; Dv | ε

Dp ::= proc p(name x) is S; Dp | ε
```

The underlying idea is that in a procedure invocation call p(a) we syntactically replace every occurrence of the formal parameter x inside the body of p by the actual parameter a (having put a in brackets, following Backus and Naur (1963)). We write this as S[x ← a]. Note that this is something
