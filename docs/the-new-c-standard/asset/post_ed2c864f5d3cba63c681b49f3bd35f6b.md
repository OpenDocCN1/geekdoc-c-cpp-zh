
```c
int glob;
char *pc;
void *pv;

void f(void)
{
    glob ? pc : pv; /* does not affect the conformance status of the program */
    // ill-formed
}
```

## Semantics

The first operand is evaluated;

## Commentary

Much of the discussion on the evaluation of the controlling expression of an **if** statement is applicable here.

## Common Implementations

The only difference between evaluating this operand and a controlling expression is that in the former case it is possible for more processor registers to be in use, holding results from the evaluation of other subexpressions. (This likelihood of increased register pressure may result in spilling for processors with relatively few registers—e.g., Intel x86.) However, whether the overall effect of using a conditional operator is likely to be small, compared to an **if** statement, will depend on the characteristics of the expression and optimizations performed.

there is a sequence point after its evaluation.

## Commentary

Unlike the controlling expression in a selection statement, this operand is not a full expression, so this specification of a sequence point is necessary to fully define the evaluation order. The discussion on the logical-AND operator is applicable here.

**5.16p1** All side effects of the first expression except for destruction of temporaries (12.2) happen before the second or third expression is evaluated.

The possible difference in behavior is the same as for the function-call operator.

The second operand is evaluated only if the first compares unequal to 0;

## Commentary

Because the operand might not be evaluated, replacing a conditional operator by a function call, taking three arguments, would not have the same semantics.

## Coding Guidelines

The guideline discussion on the logical-AND operator is applicable here.

the third operand is evaluated only if the first compares equal to 0;

## Commentary

Either the second or the third operand is always evaluated, but never both.

the result is the value of the second or third operand (whichever is evaluated), converted to the type described below.[99]

## Commentary

The conversion, to a common compatible type, ensures that the result of evaluating either operand has the same value representation.

## Common Implementations

This places a requirement on the generated machine code to ensure that the result value is always left in the same register or storage location. Subsequent machine instructions will reference this single location.

## Coding Guidelines

The difference between an if statement and a conditional operator is that in the latter case there is a result that can appear as the operand of another operator. Measurements of existing source suggest that developers have significantly more experience dealing with if statements than conditional operators. Using a conditional operator in a context in the visible source, where its result is not used (i.e., is not an operand to another operator), fails to take advantage of a developer’s greater experience in dealing with if statements. However, such usage is rare and a guideline recommending the use of an if statement in this case is not considered worthwhile.

The conditional operator is not necessary for the writing of any program; it is always possible to rewrite source so that it does not contain any conditional operators. Similarly source can be rewritten, replacing some if statements by conditional operators. How does the cost/benefit of using an if statement compare to that of using a conditional operator? The two main issues are comprehension and maintenance:

- From a reader’s perspective, the comprehension of a conditional operator may, or may not, require more cognitive effort than comprehending an if statement. For instance, in the following example the use of an if statement highlights the controlling expression while the single assignment highlights that the array a is being modified (which needs to be deduced by reading two statements in the former case):

```
1    if (x)
2        a[y]=0;
3    else
4        a[z]=0;
5
6    a[x ? y : z]=0;
```

When the expression being assigned to is complex, significant reader effort may be required to deduce that the two complex expressions are the same. Use of a conditional operator removes the need to make this comparison.

```
1    if (x)
2        a[complicated_expr]=y;
3    else
4        a[complicated_expr]=z;
5
6    a[complicated_expr]=(x ? y : z);
```

When an expression in a substatement, of an if statement, contains a reference to an object that also occurs in the controlling expression, for instance:

```
1    if (x < 5)
2        a[10-x];
3    else
4        a=x;
5
6    a=(x < 5 ? 10-x : x);
```

readers may need to keep information about the condition in their minds when comprehending the source in both cases (i.e., maximum cognitive load is very similar, if not the same). When an expression in a substatement does not contain such a reference, readers do not need to evaluate information about the conditional to comprehend that statement. Compared to selection statements the maximum cognitive effort is likely to be less.

- In the following example a source modification requires that both y and z be assigned to b, instead of a, can be performed by editing one identifier in the case of the conditional operator usage, while the if statement usage requires two edits. However, a modification that required additional statements to be executed, if x were true (or false), would require far less editing for the if statement usage.

```
1   if (x)
2       a=y;
3   else
4

5       a=z;
6

6   a = (x ? y : z);
```

if statements occur in the visible source much more frequently than conditional operators. One reason is that in many cases the else arm is not applicable (only 18% of if statements in the visible form of the .c files contain an else arm). Because of this usage pattern readers receive more practice with the use of if statements. Given this difference in familiarity, it is not surprising that conditional operators are used less frequently than might be expected.

If an attempt is made to modify the result of a conditional operator or to access it after the next sequence point, the behavior is undefined.

## Commentary

The discussion on the function-call operator result and its implementation details are applicable here.

## C90

Wording to explicitly specify this undefined behavior is new in the C99 Standard.

## C++

The C++ definition of lvalue is the same as C90, so this wording is not necessary in C++.

## Coding Guidelines

The code that needs to be written to generate this behavior is sufficiently obscure and unlikely to occur that no guideline recommendation is given here.

## Example

```
1   typedef struct {
2           int mem_1;
3   } A_S;
4
5   extern int glob;
6   extern A_S s_1, s_2;
7
8   void f(void)
9   {
10      int *p_1 = &((glob == 1) ? s_1 : s_2).mem_1);
11

12      *p_1 = 2; /* Undefined behavior. */
13  }
```

1279 If both the second and third operands have arithmetic type, the result type that would be determined by the usual arithmetic conversions, were they applied to those two operands, is the type of the result.

## Commentary

There is no interaction between the types of the second and third operands and the first operand.

## Other Languages

In Java:[518]

> If one of the operands is of type T where T is byte, short, or char, and the other operand is a constant expression of type int whose value is representable in type T, then the type of the conditional expression is T.

## Coding Guidelines

If developers use the analogy of an if statement when reasoning about the conditional operator, they are unlikely to consider the effects of applying the usual arithmetic conversions to the operands (although your author is not aware of a case where a failure to take account of these conversions has resulted in a program fault). However, this may be due to use of the conditional operator being comparatively rare (and these guideline recommendations are not intended to cover rarely occurring construct).
For the purposes of these guideline recommendations, the role of the result is the same as the role of the second and third operands.

1280 If both the operands have structure or union type, the result has that type.

## Commentary

Both operands are required to have the same structure or union type.

## Common Implementations

The generated machine code may depend on what operation is performed on the result of the conditional operator. For instance, a simple member access (x ? s1:s2).m may generate the same machine code as if (x ? s1.m : s2.m) had been written. For more complicated cases, an implementation may load the address of the two operands into a register for subsequent indirect accesses.

## Coding Guidelines

The form (x ? s1:s2).m has the advantage, over (x ? s1.m : s2.m), that a change to the member selected only requires a single source modification (one of the two modifications needed in the latter form may be overlooked). Also the former requires less effort to recognize as always accessing member m. (In the latter form the names of the two selected members needs to be checked.)

1281 If both operands have void type, the result has void type.

## Commentary

This is one of the three cases where an operator does not return a value.

## Coding Guidelines

If the operands have void type, the only affect on the output of the program is through the side effects of their evaluation. Such usage embedded in the visible form of an expression (that is not automatically generated, or the result of nested macro expansions) may be making assumptions about the order in which the operands of an expression are evaluated. This issue is covered by a guideline recommendation.

1282 If both the second and third operands are pointers or one is a null pointer constant and the other is a pointer, the result type is a pointer to a type qualified with all the type qualifiers of the types pointed-to by both operands.
