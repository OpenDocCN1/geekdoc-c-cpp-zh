# Answer

No. The cases in a switch must either have integer constants or constant expressions that evaluate to integer costants.

# Question 16

In which order do the Relational, Arithmetic, Logical and Assignment operators get evaluated in C?

# Answer

Arithmetic, Relational, Logical, Assignment

# Question 17

How come that the C standard says that the expression

```
j = i++ * ++i ;
```

is undefined, whereas, the expression

```
j = i++ && i++ ;
```

is perfectly legal?

# Answer

According to the C standard an object's stored value can be modified only once (by evaluation of expression) between two sequence points. A sequence point occurs:

+   - At the end of full expression (expression which is not a sub-expression in a larger expression)

+   - At the &&, || and ?: operators

+   - At a function call (after the evaluation of all arguments, just before the actual call)

Since in the first expression i is getting modified twice between two sequence points the expression is undefined. Also, the second expression is legal because a sequence point is occurring at &&, and i is getting modified once before and once after this sequence point.

# Question 18

If a[i] == i++ is undefined, then by the same reason i = i + 1 should also be undefined. But it is not so. Why?

# Answer

The standard says that if an object is to get modified within an expression, then all accesses to it within the same expression must be