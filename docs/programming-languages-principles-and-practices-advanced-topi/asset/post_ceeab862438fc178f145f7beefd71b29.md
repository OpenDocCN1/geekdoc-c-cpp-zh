
An environment in Scheme is essentially a symbol table that associates identifiers with values.

- 3. A parenthesized expression or list is evaluated in one of two ways:
  - a. If the first item in the expression is a Scheme keyword, such as `if` or `let`, a special rule is applied to evaluate the rest of the expression. Scheme expressions that begin with keywords are called special forms, and are used to control the flow of execution. We will have more to say about special forms in a moment.
  - b. Otherwise, the parenthesized expression is a function application. Each expression within the parentheses is evaluated recursively in some unspecified order; the first expression among them must evaluate to a function. This function is then applied to remaining values, which are its arguments.

We can apply these rules to the sample Scheme expressions as follows: 42, "hello!", #t, and #\a evaluate to themselves; a and hello are looked up in the environment and their values returned; (+ 2 3) is evaluated by looking up the value of + in the environment—it returns a function value, namely, the addition function, which is predefined—and then applying the addition function to the values of 2 and 3, which are 2 and 3 (since constants evaluate to themselves). Thus, the value 5 is returned. Similarly, (* (+ 2 3) (/ 6 2)) evaluates to 15. The expression (2.1 2.2 2.3 3.1), on the other hand, cannot be evaluated successfully, because its first expression 2.1 is a constant that is not a function. This expression does not represent a Scheme special form or function application and results in an error if evaluation is attempted.

The Scheme evaluation rule implies that all expressions in Scheme must be written in prefix form. It also implies that the value of a function (as an object) is clearly distinguished from a call to the function: The function value is represented by the first expression in an application, while a function call is surrounded by parentheses. Thus, a Scheme interpreter would show behavior similar to the following:

```
> +
#|PROCEDURE: +|

> (+ 2 3)
5      ; a call to the + procedure with arguments 2 and 3
```

Note that a Scheme end-of-line comment begins with a semicolon.

A comparison of some expressions in C and Scheme is given in Figure 3.2.

| C | Scheme |
|---|---|
| 3 + 4 * 5 | (+ 3 (* 4 5)) |
| (a == b) && (a != 0) | (and (= a b) (not (= a 0))) |
| gcd(10,35) | (gcd 10 35) |
| gcd | gcd |
| getchar() | (read-char) |

Figure 3.2 Some expressions in C and Scheme

The Scheme evaluation rule represents applicative order evaluation. All subexpressions are evaluated first so that a corresponding expression tree is evaluated from leaves to root. Thus, the Scheme expression (* (+ 2 3) (+ 4 5)) is evaluated by first evaluating the two additions and then evaluating the resultant expression (* 5 9), as indicated by a bottom-up traversal of the expression tree shown in Figure 3.3.

![](img/85124354cf8e5cf8b578cdba2a298d9b_61_0.png)

This corresponds to the evaluation of (2 + 3) * (4 + 5) in a language like C, where expressions are written in infix form.

Since data and programs in Scheme follow the same syntax, a problem arises when data are represented directly in a program. As noted above, we can represent a list of numbers in Scheme by writing it inside parentheses, with spaces separating the numbers, as in:

```
(2.1 2.2 3.1)
```

However, this list will generate an error if given to the interpreter directly, because Scheme will try to evaluate it as a function call. Thus, the need arises to prevent the evaluation of a list and to consider it to be a list literal (much like simple atomic literals evaluate to themselves). This is accomplished by a special form whose sole purpose is to prevent evaluation. This form uses the Scheme keyword quote. The special rule for evaluating a quote special form is to simply return the expression following quote without evaluating it:

```
> (2.1 2.2 3.1)
Error: the object 2.1 is not a procedure
(quote (2.1 2.2 3.1))
(2.1 2.2 3.1)
> (quote scheme)
scheme
```

Note that the last expression returns a Scheme symbol. Symbols actually form a distinct data type in Scheme. When they are evaluated, symbols are treated as identifiers or names that refer to values. When they are quoted, symbols are taken literally as they are. They can be added to lists and compared for equality to other symbols. The inclusion of symbols as an explicit data type makes Scheme an excellent language for processing any kind of symbolic information, including Scheme programs themselves. We shall have more to say about symbolic information processing later in this section.

The quote special form is used so often that there is a special shorthand notation for it—the single quotation mark or apostrophe:

```
> '(2.1 2.2 3.1)
(2.1 2.2 3.1)
```

Because all Scheme constructs are expressions, we need expressions that govern the control of execution. Loops are provided by recursive call, but selection must be given by special forms. The basic forms that do this are the **if** form, which is like an **if-else** construct, and the **cond** form, which is like an **if-elseif** construct. (Note that **cond** stands for **conditional expression**.)

```
(if (= a 0) 0      ; if a = 0 then return 0
     (/ 1 a))      ; else return 1/a

(cond ((= a 0) 0)   ; if a=0 then return 0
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
(lambda param-list body)
```
