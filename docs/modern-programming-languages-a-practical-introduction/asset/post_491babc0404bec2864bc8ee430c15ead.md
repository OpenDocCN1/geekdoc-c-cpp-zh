
Different languages have different ideas about how to organize operators into precedence levels. The C language has 15 precedence levels; Pascal has five; Smalltalk has just one for all binary operators. Saying that Smalltalk has just one precedence level is really a sneaky way of saying that there is no precedence in Smalltalk; since no binary operator has higher precedence than another, precedence is not relevant. Pascal's five precedence levels are easy to remember, but the parse trees for Pascal expressions are sometimes counterintuitive. For example, this Pascal expression shows a common beginner's mistake:

```
a <= 0 or 100 <= a
```

Since the `or` operator has higher precedence than `<=`, the subexpression `0 or 100` is evaluated first, causing an error. The example is intuitively clear to the human reader, but it is not parsed in an intuitively clear way by Pascal. It would be nice if it were possible to use a simple collection of precedence rules, like Pascal's, to make expressions that are parsed in an intuitively clear way. But the sad fact is that it often takes a complicated set of rules to make computers behave in a way that agrees with human intuition. C's complicated precedence scheme, using 15 precedence levels, enables it to parse most expressions reasonably. But C has a different problem: its precedence rules are so complicated that most C programmers cannot remember them all. For example, few C programmers could tell you exactly what computation is signified by this expression, which is completely decided by precedence:

```
a = b < c ? * p + b * c : 1 << d ()
```

Of course, almost all languages allow you to add unnecessary parentheses to make expressions more readable. Even relatively simple expressions can be more readable with explicit parentheses. Compare `a+b*c+d` with `a + (b*c) + d`, for example; the first form can be read, but the second form can be read with less effort.

## 3.4 Associativity

The grammar G5 still has a problem. For the expression `a+b+c`, it generates two different parse trees:

![](img/59c71329d91531d37012d04b9ebf1704_54_0.png)

The first parse tree corresponds to a+(b+c), and the second corresponds to (a+b)+c. In this case, of course, the two different computations produce the same result. In general, however, the choice may be important; as we saw earlier, a-(b-c) does not produce the same result as (a-b)-c. The grammar for a language must generate only one parse tree for each expression. When an expression contains a sequence of operations that are not parenthesized and are all at the same level of precedence, such as a+b+c, which parse tree is chosen? In most languages the expression a+b+c specifies (a+b)+c, and we say that the + operator is left associative. Similarly, the * operator is left associative in most languages, so the expression a*b*c is taken to mean (a*b)*c.

Assuming that we want our language to work this way too, grammar G5 needs to be fixed to eliminate the right-associative parse trees for both operators. This change does the trick:

```
G6: <exp> ::= <exp> + <mulexp> | <mulexp>
<mulexp> ::= <mulexp> * <rootexp> | <rootexp>
<rootexp> ::= ( <exp> ) |
| a | b | c
```

The new grammar G6 generates the same language as before, but it now forces trees to grow down to the left, like this:

![](img/59c71329d91531d37012d04b9ebf1704_55_0.png)

A rough intuition about what left associativity means is that a sequence of left-associative operators (at the same level of precedence and without explicit parentheses) is evaluated from left to right. A more detailed understanding, as suggested by the example above, is tied to parse trees: the grammar does not allow a left-associative operator to appear in the parse tree as the right child of another operator at the same level of precedence, without explicit parentheses.

Notice that in G6 productions are recursive on only one side of each operator. G5 had the production <exp> := <exp> + <exp>. This rule uses the non-terminal symbol <exp> recursively on both the left and right sides of the + operator. That allows the parse trees to grow down to either the left or the right. G6 uses this production instead: <exp> := <exp> + <mulexp>. This is recursive only on the left side of the operator. In general, each operator in a language can be either left-associative or right-associative. Making a left-associative operator requires a left-recursive production in the grammar; making a right-associative operator requires a right-recursive production.

Most binary infix operators in most languages are left associative, but there are occasional exceptions. In Java, for example, the equal sign is treated as an operator that performs assignment. The expression a=1 has a value (1) and a side effect (assignment of the value 1 to the variable a). The = operator is right associative. This is clearly proper, since it allows the expression b=a=1 to neatly assign 1 to both b and a. Another example is the :: operator in ML. This operator is used to attach a new element onto the front of a list. The ML expression 1 :: [2, 3, 4] evaluates to the list [1, 2, 3, 4]. The :: operator is right associative. Again, this is clearly proper, since it allows the expression 1 :: 2 :: [3, 4] to neatly evaluate to the list [1, 2, 3, 4]. Yet another example of a right-associative operator is the exponentiation operator in Fortran, **. Some languages also have non-associative operators. In Prolog, for example, the expression 1 < 2 < 3 cannot be parsed, because < is non-associative. Explicit parentheses are required, as in the expression 1 < (2 < 3). (Even with parentheses, the expression is nonsense and cannot be evaluated, but without parentheses it cannot even be parsed.)

## 3.5 Other Ambiguities

The grammars G4 and G5 generated two different parse trees for the same string. Grammars like that are called ambiguous grammars.

A grammar is ambiguous if it allows the construction of two different parse trees for the same string.

The structure of a parse tree should reflect the meaning of the program, so grammars certainly should be unambiguous. The last two sections showed how to eliminate ambiguities related to precedence and associativity. The resulting grammar G6 was unambiguous. So far so good. But although precedence and associativity are important concerns for expressions, other programming-language constructs can have ambiguous grammars as well.

Consider, for example, the case of the dangling else—a classic problem that shows up in many different languages, including Pascal, PL/I, and the C-family languages. Here is a grammar for a simple language with an if-then-else statement that has an optional else part:

```
<stmt> ::= <if-stmt> | s1 | s2
<if-stmt> ::= if <expr> then <stmt>
           | if <expr> then <stmt> else <stmt>
<expr> ::= e1 | e2
```

(For the sake of the example, this grammar treats s1 and s2 as statements, and it treats e1 and e2 as expressions.) This grammar is ambiguous, since it generates both of these parse trees for the statement if e1 then if e2 then s1 else s2:

![](img/59c71329d91531d37012d04b9ebf1704_57_0.png)

![](img/59c71329d91531d37012d04b9ebf1704_57_1.png)

The first parse tree puts the else part with the first if. That is to say, it groups the statement this way: if e1 then (if e2 then s1) else s2. The second parse tree puts the else part with the second if. That is to say, it groups the statement this way: if e1 then (if e2 then s1 else s2). The difference has an important impact on the behavior of the program. Which one is correct? Most languages have the dangling-else problem resolve it in favor of the second parse tree above. (The usual convention is that an else part always goes with the nearest unmatched if part.)

To fix the ambiguity, we have to modify the grammar in a rather subtle way. We will first create a new non-terminal symbol, <full-stmt>, that generates all the same statements as our original <stmt>, but with the else part required on every if statement:

```
<full-stmt> ::= <full-if> | s1 | s2
<full-if> ::= if <expr> then <full-stmt> else <full-stmt>
```

Now we will substitute this new non-terminal symbol in just one place in the original grammar:

```
<stmt> ::= <if-stmt> | s1 | s2
<if-stmt> ::= if <expr> then <full-stmt> else <stmt>
```
