
Table 1739.8: Occurrence of various kinds of if statement controlling expressions (as a percentage of all if statements). Where object is a reference to a single object, which may be an identifier, a member (e.g., s.m, s->m->n, or [expr]), or [expr]). integer-constant is an integer constant expression, and expression represents all other expressions. Based on the visible form of the .c files.

| Abstract Form of Control Expression | % | Abstract Form of Control Expression | % |
|---|---|---|---|
| others | 32.4 | ! function-call | 3.8 |
| object < object | 15.5 | object < integer-constant | 2.2 |
| object != object | 8.9 | object > integer-constant | 1.8 |
| ! object | 7.4 | function-call == object | 1.6 |
| function-call | 7.4 | object > object | 1.4 |
| expression | 5.7 | object != integer-constant | 1.3 |
| object == object | 4.2 | function-call == integer-constant | 1.2 |
| object == integer-constant | 4.0 | object < object | 1.1 |

Table 1739.9: Occurrence of various kinds of switch statement controlling expressions (as a percentage of all switch statements). Where object is a reference to a single object, which may be an identifier, a member (e.g., s.m, s->m->n, or [expr]). integer-constant is an integer constant expression, and expression denotes expressions that contain arithmetic and shift operators. Based on the visible form of the .c files.

| Abstract Form of Control Expression | % |
|---|---|
| object | 75.3 |
| function-call | 14.2 |
| expression | 5.2 |
| others | 3.3 |
| v object | 2.0 |

Table 1739.10: Occurrence of equality, relational and logical operators in the conditional expression of an if statement (as a percentage of all such controlling expressions and as a percentage of all occurrences each operator in the source). Based on the visible form of the .c files. The percentage of controlling expressions may not sum to 100% because more than one of the operators occurs in the same expression.

| Operator | % Controlling Expression | % Occurrence of Operator | Operator | % Controlling Expression | % Occurrence of Operator |
|---|---|---|---|---|---|
| == | 31.7 | 88.6 | >= | 3.5 | 76.8 |
| != | 14.1 | 79.7 | no relational/equality | 47.5 | — |
| < | 6.9 | 45.6 | && | 3.6 | 85.9 |
| <= | 1.9 | 88.6 | || | 14.5 | 82.3 |
| > | 3.5 | 84.9 | no logical operators | 84.2 | — |

## Semantics

1740 A selection statement selects among a set of statements depending on the value of a controlling expression.

## Commentary

The term controlling expression does not appear in italic type in the Standard. This C sentence might be considered to be its first definition.

## C++

The C++ Standard omits to specify how the flows of control are selected:

> Selection statements choose one of several flows of control.

![](img/6ea6e31db55f4232776e312caa41a33e_1399_0.png)

Figure 1739.1: Number of function definitions containing a given number of selection-statements. Based on the translated form of this book's benchmark programs.

![](img/6ea6e31db55f4232776e312caa41a33e_1399_1.png)

Figure 1739.2: Number of selection-statements having a given maximum nesting level; for embedded C[397] (whose data was multiplied by a constant to allow comparison; the data for nesting depth 5 was interpolated from the adjacent points) and based on the visible form of the .c files.

## Coding Guidelines

The evaluation of a controlling expression is used to select the flow of control. The issue of side effects occurring during the evaluation is frequently discussed by developers and writers of coding guideline documents. Experience suggests that the following are the primary reasons for developers to write controlling expressions containing side effects:

- A belief that the resulting machine code is more efficient. In many cases this belief is false. For instance, most translators generate the same machine code generated for:

```
1   if (x == y)
```

and:

```
1   x = y;
2   if (x == 0)
```

- Reducing the effort needed to organize the layout of the visible source, when writing it. For instance, an assignment inside a series of nested if statements would require the use of braces:

```
1   if (x == y)
2   /* ... */
```

might have to be written as:

```
{
x=y;
if (x == 0)
/* ... */
}
```

Neither of these reasons could be said to contain an actual benefit. The cost associated with side effects in controlling expressions is the possibility that they will go unnoticed by a reader of the source (especially if scanning along the left edge looking for assignments).

The most common form of side effect in a controlling expression is assignment, in particular simple assignment. The case where the author of the code intended to type an equality operator, rather than a simple assignment operator is a fault and these coding guidelines are not intended to recommend against the use of constructs that are obviously faults. However, it is possible that a reader of the visible source will mistake a simple assignment for an equality operator (the token == is much more likely than = in the context of a controlling expression) and reducing the likelihood of such a mistake occurring is also a cost reduction.

This discussion has referred to controlling expressions as if these costs and benefits apply to their use in all contexts (i.e., selection and iteration statements). The following example shows that writing code to avoid the occurrence of side effects in controlling expressions contained with iteration statements requires two, rather than one, assignments to be used.

```
extern int glob_1,
glob_2;

void f_1(void)
{
if (glob_1 = glob_2)
;
while ((glob_1 = glob_2 + 1) != 3)
/* ... */
}

void f_2(void)
{
{
glob_1 = glob_2; /* Single statement. */
if (glob_1 == 0)
;
}
glob_1 = glob_2 + 1; /* Statement 1: always occurs. */
while (glob_1 == 3)
{
/* ... */
glob_1 = glob_2 + 1; /* Statement 2: occurs after every iteration. */
}
}
```

Duplicating the assignment to glob_1 creates a maintenance dependency (any changes to one statement need to be reflected in the other). The increase in cost caused by this maintenance dependency is assumed to be greater than the cost reduction achieved from reducing the likelihood of a simple assignment operator being mistaken treated as an equality operator.

The simple assignment operator shall not occur in the controlling expression of an if statement.

Experience has shown that there are a variety of other constructs, appearing in a controlling expression, that developers have difficulty comprehending, or simply miscomprehend when scanning the source. However, no other constructs are discussed here. The guideline recommendation dealing with the use of the assignment operator has the benefit of simplicity and frequency of occurrence. It was difficult enough analyzing the cost/benefit case for simple assignment and others are welcome to address more complicated cases.

Experience has shown that many developers use the verbal form “if expression is not true” when thinking about the condition under which an else form is executed. This use of not can lead to double negatives when reading some expressions. For instance, possible verbal forms of expressing the conditions under which the arms of an if statement are executed include:

```
1 if (!x)
2    a(); /* Executed if not x. */
3 else
4    b(); /* Executed if not x is not true. */
5    /* Executed if x is equal to 0. */
6    /* Executed if x is not equal to 0. */
7
8 if (x != y)
9    c(); /* Executed if x is not equal to y. */
10 else
11    d(); /* Executed if x is not equal to y is not true. */
```

The possible linguistic impact of the ! operator on expression comprehension is discussed elsewhere.

## C 1740.2

The top-level operator in the controlling expression of an if statement shall not be ! or != when that statement also contains an else arm.

If the value of the controlling expression is known at translation time, the selection statement may contain dead code and the controlling expression is redundant. These issues are discussed elsewhere.

## Usage

In the translated form of this book's benchmark programs 1.3% of selection-statements and 4% of iteration-statements have a controlling expression that is a constant expression. Use of simple, non-iterative, flow analysis enables a further 0.6% of all controlling expressions to be evaluated to a constant expression at translation time.

A selection statement is a block whose scope is a strict subset of the scope of its enclosing block.

## Commentary

```
enum {a, b};
int different(void)
{
    if (sizeof(enum {b, a}) != sizeof(int))
        return a; // a == 1
    return b; /* which b? */
}
```

In C89, the declaration enum {b, a}; persists after the if-statement terminates; but in C99, the implied block that encloses the entire if statement limits the scope of that declaration; therefore the different function returns different values in C89 and C99. The Committee views such cases as unintended artifacts of allowing declarations as operands of cast and sizeof operators; and this change is not viewed as a serious problem.

See the following C sentence for a further discussion on the rationale.
