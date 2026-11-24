Because all Scheme constructs are expressions, we need expressions that govern the control of execution. Loops are provided by recursive call, but selection must be given by special forms. The basic forms that do this are the **if** form, which is like an **if-else** construct, and the **cond** form, which is like an **if-elseif** construct. (Note that **cond** stands for **conditional expression**.)

```
(if (= a 0) 0      ; if a = 0 then return 0
     (/ 1 a))      ; else return 1/a

(cond((= a 0) 0)   ; if a=0 then return 0
      ((= a 1) 1)  ; elseif a=1 then return 1
      (else (/ 1 a))) ; else return 1/a
```

The semantics of the expression (**if** _exp1 exp2 exp3_) dictate that _exp1_ is evaluated first; if the value of _exp1_ is the Boolean value false (#f), then _exp3_ is evaluated and its value returned by the **if** expression; otherwise, _exp2_ is evaluated and its value is returned. Also, _exp3_ may be absent; in that case, if _exp1_ evaluates to false, the value of the expression is undefined.

Similarly, the semantics of (**cond** _exp1 ... expn_) dictate that each _expi_ must be a pair of expressions: _expi_ = (_fst snd_). Each expression _expi_ is considered in order, and the first part of it is evaluated. If _fst_ evaluates to #f (true), then _snd_ is evaluated, and its value is returned by the cond expression. If none of the conditions evaluates to #f, then the expression in the **else** clause is evaluated and returned as the value of the cond expression (i.e., the keyword **else** in a cond clause can be thought of as always evaluating to #f). If there is no **else** clause (the **else** clause is optional) and none of the conditions evaluates to #f, then the result of the **cond** is undefined.

Notice that neither the **if** nor the **cond** special form obey the standard evaluation rule for Scheme expressions. If they did, all of their arguments would be evaluated each time, regardless of their values. This would then render them useless as control mechanisms. Instead, the arguments to such special forms are **delayed** until the appropriate moment. Scheme function applications use pass by value, while special forms in Scheme and Lisp use delayed evaluation. Delayed evaluation, an important issue in functional programming, is discussed further in Section 3.4.

Another important special form is the **let**, which allows variable names to be bound to values within an expression:

```
> (let ((a 2) (b 3)) (+ a b))
5
```

The first expression in a **let** is a binding list, which associates names to values. In this binding list of two bindings, a is given the value 2 and b the value 3. The names a and b can then be used for their values in the second expression, which is the body of the **let** and whose value is the returned value of the **let**. Note that **let** provides a local environment and scope for a set of variable names, in much the same manner as temporary variable declarations in block-structured languages such as Java and Python. The values of these variables can be accessed within the **let** form, but not outside it.

To develop a Scheme program, we must also have a way of creating functions. This is done using the lambda special form (the term **lambda** comes from Church's lambda calculus). A **lambda** expression has the following form:

```
(Lambda param-list body)
```