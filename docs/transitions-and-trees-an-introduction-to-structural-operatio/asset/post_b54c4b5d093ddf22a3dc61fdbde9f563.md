
[VARBSS]
\(env_{VMO}, lib \vdash a \to v\)
-----------------------------------
\(env_{VMO} \vdash \langle D_V, env_{V'}, sto' \rangle \to (env_{V'}, sto')\)
where \(env_{V'} = env_V[x \mapsto l]\)
and \(sto' = sto[l \mapsto v][next \mapsto new l]\)

[NONEBSS] \(env_{VMO} \vdash \langle \epsilon, env_V, sto \rangle \to (env_V, sto)\)

## Table 9.9 The semantics of variable declarations

[NONEBSS] \(env_M \vdash \langle \epsilon, env_M \rangle \to env_M\)

[METHODBSS]
\(env_M \vdash \langle D_M, env'_M \rangle \to env'_M\)
-----------------------------------
\(env_M \vdash \langle \text{method } m \text{ is } S; D_M, env_M \rangle \to env'_M\)
where \(env''_M = env_M[m \mapsto (S, env_V, env_M, env_O)]\)

## Table 9.10 The semantics of method declarations

and our transition system for method declarations is
\((DecM \times EnvM \cup EnvM, \to, EnvM)\).
The transition rules are given in Table 9.10.

Object declarations have a semantics that involves creation of new objects, and transitions must be relative to the class library. Moreover, new locations will be used to store the objects that have been declared. Transitions are therefore of the form
\(lib \vdash \langle D_O, env_O, sto \rangle \to env'_O, sto'\)
and the transition system is
\((DecO \times EnvO \times Sto \cup Sto, \to, EnvO \times Sto)\).
The transition rules are shown in Table 9.11. The important rule here is [OBJECTBSS]. Whenever an object o is declared, we first need to look up the contents of an object of class c in the class library. Then these declarations are performed, and a new location is added to the environment. In this location we place the environments that we obtained by performing the declarations of local variables, methods and objects.

Object sequences are crucial, since these are the paths that tell us where to find methods and instance variables. The result of evaluating an object sequence is a triple of environments that describe the bindings that hold in the subobject which is found at the end of the path.

Therefore, we see that transitions are of the form
```
env_{VMO}, sto \vdash O \to env_{VMO}'
```
and the transition system is
```
(Oexp \cup EnvV \times EnvM \times EnvO, \to, EnvV \times EnvM \times EnvO).
```
The transition rules are given in Table 9.12.

Object expressions The value of an object expression is the environment triple env_{VMO} that holds at the end of the object expression path together with a modified store.

Therefore transitions are of the form
```
env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto')
```
and our transition system is
```
(Oexp \times Sto \cup Sto, \to, Sto).
```

| Rule | Judgment |
|------|----------|
| [NONE-SEQBSS] | \(env_{VMO}, sto \vdash e \to env_{VMO}\) |
| [SOME-SEQBSS] | \(env_{VMO}, sto \vdash O \to env_{VMO}''\) |
| | \(env_{VMO}, sto \vdash O.o \to env_{VMO}'\) |
| | where \(env_{VMO}''(o) = l\) |
| | and \(sto(l) = env_{VMO}'\) |

## Table 9.12 The semantics of object sequences

The semantics of object expressions is given in Table 9.13.

The evaluation of an object expression can modify the store, since the object expression can start with a dynamically created object that will typically need to use new locations. To see this, consider the rule [NEWBSS]. Here, the first premise \(env_O \vdash (D_V, env_{VMO}', sto) \to (env'', sto')\) describes that the local declarations of the class are performed. The local variables will need to be bound to fresh locations.

Note that, for an object expression new c.O, the rule [SEQ-EXPBSS] and then the rule [NONE-SEQBSS] from Table 9.12 will eventually be invoked to return an environment triple. Since we want to return all three components in our evaluation of an object expression, the env_M component will have to be present as an assumption in the semantics of object sequences, even though a method environment does not appear to be necessary when the rules for sequences are seen in isolation.

Arithmetic expressions have a big-step semantics which is almost as before. Transitions are of the form
```
env_{VMO}, lib, sto \vdash a \to v,
```
so the transition system is
```
(Aexp, \to, \mathbb{Z}),
```
The notable modification is the rule for extended variables; here we may dynamically create an object and return the value of one of its instance variables. Therefore the evaluation must be relative to the class library lib. Note that any store modifications that may result from evaluating an extended variable of this kind are discarded in the conclusion of [EVARBSS]. This rule can be seen in Table 9.14.

## A moment's thought 9.6 Why are the store modifications discarded?

```
[SEQ-EXPBSS]
\frac{env_{VMO}, sto \vdash O \to env_{VMO}'}{env_{VMO}, lib \vdash (O, sto) \to (env_{VMO}', sto')}
```

```
[NEW-EXPBSS]
\begin{aligned}
&env'_V \vdash (D_V, env'_V, sto) \to (env'_V, sto') \\
&env'_V, env'_M \vdash (D_M, env'_M) \to env''_M \\
&lib \vdash (D_O, env_O, sto) \to (env'_O, sto'') \\
&env''_{VMO}, lib, sto'' \vdash O \to env'_{VMO}
\end{aligned}
\frac{}{env_{VMO}, lib \vdash (new c.O, sto) \to (env'_{VMO}, sto')}
\text{where lib } c = (D_V, D_M, D_O, env_{VMO}^1)
\text{and } sto'' = sto'[l \mapsto env_{VMO}']
```

## Table 9.13 The semantics of object expressions

```
[EVARBSS]
\frac{env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto')}{env_{VMO}, lib \vdash (OE.x, sto) \to v}
\text{where } env'_V(x) = l \text{ and } sto'(l) = v
```

## Table 9.14 Evaluating extended variables (in the semantics of arithmetic expressions)

## Problem 9.7 Complete the definition of the semantics of Aexp.

## Problem 9.8 Give the definition of the semantics of Bexp.

Statements modify the store. The execution of a statement may need to consult the bindings of all forms, so transitions are of the form
```
env_{VMO}, lib \vdash \langle S, sto \rangle \to sto'
```
Here, there are three interesting transition rules, which are the ones shown in Table 9.15.

The rule [CALL-METHODBSS] describes the behaviour of a method call call m. Here we first need to retrieve the body of the method which is referred to by the object path expression M. We do this by evaluating the prefix OE and then looking up m in the method environment that we got from the evaluation of OE. Finally, we can execute the body of method m using the environments known at declaration time.

[CALL-METHODBSS]
\(env_{VMO}, lib \vdash (OE, sto) \to (env_{VMO}', sto'')\)
\(env_{VMO}'', lib \vdash (S, sto'') \to sto'\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle call M, sto \rangle \to sto'\)
where \(M = OE.m\)
and \(env_{VMO}'(m) = (S, env_{VMO}'')\)

[VAR-ASSIGNBSS]
\(env_{VMO}, lib \vdash (O, sto) \to (env_{VMO}'', sto')\)
\(env_{VMO}, lib \vdash (a, sto') \to v\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle X := a, sto \rangle \to sto'[l \mapsto v]\)
where \(X = O.x\)
and \(env_{VMO}''(x) = l\)
and \(sto'(l) = v\)

[OBJ-ASSIGNBSS]
\(env^1_V[next \mapsto new l] \vdash (D_V, env^1_V, sto) \to (env''_V, sto'')\)
\(env''_V, env^1_M \vdash \langle D_M, env^1_M \rangle \to env''_M\)
\(env_{VMO}, lib \vdash (D_O, env_{VMO}, sto) \to (env'_{VMO}, sto'')\)
-----------------------------------------
\(env_{VMO}, lib \vdash \langle o := new c, sto \rangle \to sto'\)
where \(lib c = (D_V, D_M, D_O, env_{VMO}^1)\)
and \(sto' = sto''[l \mapsto env'_{VMO}]\)
and \(l = env_O(o)\)

## Table 9.15 Important transition rules for statements

## A moment's thought 9.9

Many object-oriented languages allow an object to call any of its own methods. Why is this not possible in the semantics given here?

The rule [VAR-ASSIGNBSS] requires us to first find the location referred to by the extended variable X. This is similar to what we have just described; the main difference is that the extended variable cannot start with a dynamically created object, since this would not make sense.

In the rule [OBJ-ASSIGNBSS] we first look up the information about the class c, namely the initial environments env^1_V and env^1_M known when c was declared and the declarations D_V, D_M and D_O that must be made in any object instance. We then perform these declarations; note that the next-pointer must be updated to point to the next free location at the time of the assignment.
