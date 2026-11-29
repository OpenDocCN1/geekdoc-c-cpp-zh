
```
i = i + 1;
a[i] = i;
```

## Commentary

The phrase statement expressions is used to make a distinction between the full expression contained within the statement and the syntactic construct expression-statement. Expressions can exhibit undefined behavior, but statements cannot (or at least are not defined by the standard to do so).

## Other Languages

Even languages that don't contain the ++ operator can exhibit undefined behavior for one of these cases. If a ++ operator is not available, a function may be written by the developer to mimic it (e.g., a[post_inc(i)] := i). Many languages do not define the order in which the evaluation of the operands in an assignment takes place, while a few do.

footnote 72) The syntax specifies the precedence of operators in the evaluation of an expression, which is the same as the order of the major subclauses of this subclause, highest precedence first.

## Commentary

Every operator is assigned a precedence relative to the other operators. When an operand syntactically appears between two operators, it binds to the operator with highest precedence. In C there are thirteen levels of precedence for the binary operators and three levels of precedence for the unary operators.

Requirements on the operands of operators, and their effects, appear in the constraints and semantics subclauses. These occur syntactically after the corresponding syntax subclause.

## Other Languages

Many other language specification documents use a similar, precedence-based, section ordering. Ada has six levels of precedence, while operators in APL and Smalltalk all have the same precedence (operator/operand binding is decided by associativity).

## Example

In the expression a+b*c multiply has a higher precedence and the operand b is operated on by it rather than the addition operator.

Thus, for example, the expressions allowed as the operands of the binary + operator (6.5.6) are those expressions defined in 6.5.1 through 6.5.6.

## Commentary

The subclauses occur in the standard in precedence order, highest to lowest. For instance, in a + b*c the result of the multiplicative operator (discussed in clause 6.5.5) is an operand of the additive operator (discussed in clause 6.5.6). Also the ordering of subclauses within a clause follows the ordering of the nonterminals listed in syntax clause.

The exceptions are cast expressions (6.5.4) as operands of unary operators (6.5.3), and an operand contained between any of the following pairs of operators: grouping parentheses () (6.5.1), subscripting brackets [] (6.5.2.1), function-call parentheses () (6.5.2.2), and the conditional operator ?: (6.5.15).

## Commentary

A cast-expression is a separate subclause because there is a context where this unary operator is not permitted to occur syntactically as the last operator operating on the left operand of an assignment operator (although some implementations support this usage as an extension). In this context a unary-expression is required.

The parentheses (), subscripting brackets [], and function-call parentheses () all provide a method of enclosing an expression within a bracketing construct that cuts it off from the syntactic effects of any

- 6.5.1 primary-expression
- 6.5.2 postfix-expression
- 6.5.3 unary-expression
- 6.5.4 cast-expression
- 6.5.5 multiplicative-expression
- 6.5.6 additive-expression

surrounding operators. The conditional operator takes three operands, each of which are different syntactic expressions.

## Other Languages

Many languages do not consider array subscripting and function-call parentheses as operators.

## 954 Within each major subclause, the operators have the same precedence.

## Commentary

However, the operators may have different associativity.

## C++

This observation is true in the C++ Standard, but is not pointed out within that document.

## Other Languages

Many language specification documents are similarly ordered.

## 955 Left- or right-associativity is indicated in each subclause by the syntax for the expressions discussed therein.

## Commentary

Every binary operator is specified to have an associativity, which is either to the left or to the right. In C the assignment operators and the conditional ternary operators associate to the right; all other binary operators associate to the left. Associativity controls how operators at the same precedence level bind to their operands. Operators with left-associativity bind to operands from left-to-right. Operators with right-associativity bind from right-to-left.

Most syntax productions for C operators follow the pattern $X_n \Rightarrow X_n op X_{n+1}$ where $X_n$ is the production for the operator, $op$, having precedence $n$ (i.e., they associated to the left); for instance, $i / j / k$ is equivalent to $(i / j) / k$ rather than $i / (j / k)$. The pattern for *conditional-expression* (and similarly for *assignment-expression*) is $X_n \Rightarrow X_{n+1} ? X_{n+1} : X_n$ (i.e., it associates to the right); for instance, $a ? b : c ? d : e$ is equivalent to $a ? b : (c ? d : e)$ rather than $(a ? b : c) ? d : e$.

## Other Languages

Most algorithmic languages have similar associativity rules to C. However, operators in APL always associate right-to-left.

## Coding Guidelines

Like precedence, possible developer misunderstandings about how operators associate can be solved using parentheses. Expressions, or parenthesized expressions that consist of a sequence of operators with the same precedence, might be thought to be beyond confusion. If the guideline recommendation specifying the use of parentheses is followed, associativity will not be a potential source of faults. However, some of the deviations for that guideline recommendation allow consideration for multiplicative operators to be omitted from the enforcement of the guideline. For the case of adjacent multiplicative operators, this deviation should not be applied.

> **Cg 955.1** If the result of a multiplicative operator is the immediate operand of another multiplicative operator, then the two operators shall be separated by at least one parenthesis in the source.

If an expression consists solely of operations involving the binary plus operator, it might be thought that the only issue that need be considered, when ordering operands, is their values. However, there is a second issue that needs to be considered—their types. When the operand types are different, the final result can depend on the order in which they were written (which defines the order in which the usual arithmetic conversions are applied).

If the result of an additive operator is the immediate operand of another additive operator, and the operands have different promoted types, then the two operators shall be separated by at least one parenthesis in the source.

## Example

In the following the fact that j is added to i before k is added to the result is not of obvious interest until it is noticed that their types are all different.

```
extern float i;
extern short j;
extern unsigned long k;

void f(void)
{
int x, y;

x = i + j + k;

y = i / j / k; /* associates to the left: (i / j) / k */

i /= j /= k; /* /= associates to the right: i /= (j /= k) */
}
```

Associativity requires that j be added to i, after being promoted to type float. The result type of i+j (float) causes k to be converted to float before it is added. The sequence of implicit conversions would have been different had the operators associated differently, or the use of parentheses created a different operand grouping. Dividing i by j, before dividing the result by k, gives a very different answer than dividing i by the result of dividing j by k.

73) Allocated objects have no declared type.

## Commentary

The library functions that create such objects (malloc and calloc) are declared to return the type pointer to void.

## C90

The C90 Standard did not point this fact out.

## C++

The C++ operator new allocates storage for objects. Its usage also specifies the type of the allocated object. The C library is also included in the C++ Standard, providing access to the malloc and calloc library functions (which do not contain a mechanism for specifying the type of the object created).

## Other Languages

Some languages require type information to be part of the allocation request used to create allocated objects. The allocated object is specified to have this type. Other languages provide library functions that return the requested amount of storage, like C.

DR287) A floating-point status flag is not an object and can be set more than once within an expression.

## Commentary

Processors invariably set various flags after each arithmetic operation, be it floating-point or integer. For instance, in w*x + y*z after each multiplication flags status flags denoting result is zero or result overflows may be set. Floating-point status flags differ from integer status flags in that Standard library functions are available for accessing and setting their value, which makes visible the order in which operations take place.
