
binding for the same variable, lookup finds only the first one. So when the interpreter is working on a let expression, it should build the new context by adding the new binding term to the head of the list. That way, the new definition will hide any previous definitions of the same name, which is the desired behavior.

Now let's define an interpreter for Language Two.

```
val2(plus(X, Y), Context, Value) :-
    val2(X, Context, XValue),
    val2(Y, Context, YValue),
    Value is XValue + YValue.

val2(times(X, Y), Context, Value) :-
    val2(X, Context, XValue),
    val2(Y, Context, YValue),
    Value is XValue * YValue.

val2(const(X), _, X).

val2(var(X), Context, Value) :-
    lookup(X, Context, Value).

val2(let(X, Exp1, Exp2), Context, Value2) :-
    val2(Exp1, Context, Value1),
    val2(Exp2, [bind(X, Value1) | Context], Value2).
```

This val2 predicate says how to evaluate Language Two expressions. Here, it evaluates the AST for let val y = 3 in y*y end:

```
?- val2(let(y, const(3), times(var(y), var(y))), [], X).
X = 9.
```

Here is a Language Two program with nested let expressions:

```
let val y = 3 in
    let val x = y * y in
        x * x
    end
end
```

val2 evaluates the AST for that program:

```
?- val2(let(y, const(3),
        let(x, times(var(y), var(y)),
            times(var(x), var(x))),
        []).
X = 81.
```

This next example shows that the program is implementing the classic block scope rule, with inner definitions hiding outer definitions of the same name. The expression is let val y = 1 in let val y = 2 in y end end.

```
?- val2(let(y, const(1), let(y, const(2), var(y))), [], X).
X = 2.
```

This final example shows that the program can still evaluate expressions in the Language One subset. The expression here is 1+2*3.

```
?- val2(plus(const(1), times(const(2), const(3))), [], X).
X = 7.
```

## A Natural Semantics

The ideas in the val2 implementation also appear directly in a natural semantics for Language Two. As with Language One, a relation will be defined that captures how ASTs are evaluated. The same symbol will be used as before, ->, but the -> relation for Language Two is not the same as for Language One. The things that appear on the left-hand side of the new -> relation are not just ASTs, they are pairs containing an AST and the context in which to evaluate it. <E,C>->v will be written to mean that the evaluation of the AST E in the context C produces the final value v. Here are the rules defining this relation:

```
<E1,C>->v1, <E2,C>->v2
(plus(E1,E2),C)->v1+v2

<E1,C>->v1, <E2,C>->v2
(times(E1,E2),C)->v1*v2

(const(n),C)->eval(n)

(var(v),C)->lookup(C,v)

<E,C>->v1, <E2,bind(x,v1);C>->v2
(let(x,E1,E2),C)->v2
```

These five rules correspond closely to the five Prolog clauses for val2. To be complete, this semantics needs definitions for the low-level functions (+, x, and eval), the new functions bind and lookup, and the cons operation (::).

## About Errors

Language One is so simple that any syntactically correct program runs without errors. This is not the case with Language Two. In particular, a program can contain a reference to a variable that is not in the scope of any definition for that variable. The `val2` interpreter has a clear behavior in that case: it fails, indicating that no value is defined for such an expression.

```
?- val2(let(a, const(1), var(b)), [], X).
false .
```

Similarly, the `->` relation does not associate such an erroneous program with any final value.

Ordinarily, language systems perform various error checks after parsing, but before running the program. These include checking that all variables are defined and (in statically type checked languages) that there is a consistent way to assign a type to everything in the program. This part of a language definition is sometimes called the *static semantics*: parts of the definition that are neither part of the formal syntax, nor yet part of the runtime behavior. The runtime semantics we have been specifying is called the *dynamic semantics*.

One way to handle errors in a formal semantics is to specify the static semantics and the dynamic semantics separately. We could specify what it means for a Language Two program to be legal (with every reference to a variable in the scope of some definition for that variable), then allow the dynamic part of the specification to assume that the running program is legal. This takes care of all the errors that can occur in Language Two.

In full-size languages, however, there are other kinds of errors that cannot be handled so easily. The runtime behavior of exception handling must be specified in the dynamic part of the semantics. This can be done with a natural semantics. One approach is for the `->` relation to have a set of final outcomes that includes both normal and abrupt termination. For example, if a `divide` node in the AST causes an exception for division by zero, `->` might be defined to handle both outcomes.

```
{divide(const(6), const(3)), C}-><normal, 2>
```

```
{divide(const(6), const(0)), C}-><abrupt, zerodivide>
```

This book will not look at the problem of error semantics any further; it is quite challenging enough merely to give a dynamic semantics for correct programs.

## 23.4 Language Three—Adding Functions

Let's now extend Language Two by adding ML-style function values and function calls. (Don't be alarmed, it is not as difficult as it first appears!) The new tokens fn and => will be added, and the grammar will be modified to permit fn expressions and function application. Here is the syntax for Language Three:

```
<exp> ::= fn <variable> => <exp> | <addexp>
<addexp> ::= <addexp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <funexp> | <funexp>
<funexp> ::= <funexp> <rootexp> | <rootexp>
<rootexp> ::= let val <variable> = <exp> in <exp> end
           | ( <exp> ) | <variable> | <constant>
```

As in ML, function application has higher precedence than addition or multiplication. This program in Language Three makes use of the new constructs:

```
(fn x => x * x) 3
```

(The parentheses are necessary.) Two new types of AST nodes need to be defined for programs in Language Three. A node of the form apply(Function,Actual) will represent the application of the Function to the Actual parameter. A node of the form fn(Formal,Body) will represent the fn expression with the given Formal parameter and Body. So the AST for the example above is

```
apply(fn(x, times(var(x), var(x))), const(3))
```

### An Interpreter

To build a predicate val3 that interprets Language Three, start by reusing all the clauses for val2. All the previous constructs, including the let, still work the same way:

```
val3(plus(X, Y), Context, Value) :-
    val3(X, Context, XValue),
    val3(Y, Context, YValue),
    Value is XValue + YValue.

val3(times(X, Y), Context, Value) :-
    val3(X, Context, XValue),
    val3(Y, Context, YValue),
    Value is XValue * YValue.
```

```
val3(const(X), _, X).
val3(var(X), Context, Value) :-
    lookup(X, Context, Value).
val3(let(X, Exp1, Exp2), Context, Value2) :-
    val3(Exp1, Context, Value1),
    val3(Exp2, [bind(X, Value1) | Context], Value2).
```

Additional val3 clauses need to be added to handle the two new AST nodes. A fn node evaluates to a function value, which simply contains the formal parameter and the (unevaluated) function body:

```
val3(fn(Formal, Body), _, fval(Formal, Body)).
```

In this clause, note that the fn term is part of the AST, while the fval term is not—it is one of those terms the interpreter creates while evaluating an AST, like the bind terms you have already seen. The rule above makes an fval term that contains exactly the same information as the fn term from the AST: the formal parameter (a variable name from the program) and the function body (an unevaluated subtree of the AST, which will be evaluated only when the function is called with an actual parameter). You might wonder, why bother with the fval term at all—why not just have the fn term evaluate to itself? There is a reason for using two different kinds of terms, even though at the moment they contain the same information, as you will see shortly.

An apply node is evaluated by evaluating the function (remember, it evaluates to an fval term), evaluating the actual parameter, and then evaluating the function body in an environment in which the formal parameter is bound to the value of the actual parameter.

```
val3(apply(Function, Actual), Context, Value) :-
    val3(Function, Context, fval(Formal, Body)),
    val3(Actual, Context, ParamValue),
    val3(Body, [bind(Formal, ParamValue) | Context], Value).
```

That's all it takes. The new predicate val3 now interprets the function call and the function definition. Here it evaluates the expression (fn x => x * x) 3:

```
?- val3(apply(fn(x, times(var(x), var(x))),
              const(3)),
        [], X).
X = 9.
