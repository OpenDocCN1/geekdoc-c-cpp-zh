```
void f(void)
{
switch (2)
{
int loc = 99; /* strictly conforming */
// ill-formed
}
case 2: return;
}
}
```

# Example

```
extern int glob;

void f(int *p_loc)
{
switch (p_loc) /* This part of the switch statement is not within the scope of a_1. */
{
case 1 :
int a_1[glob]; /* This declaration causes a constraint violation. */

case 2: a_1[2] = 4;
break;

case 3: {
long a_2[glob]; /* Conforming: no case label within the scope of a_2. */
/* ... */
}
break;
}
}
```

The expression of each case label shall be an integer constant expression and no two of the case constant expressions in the same switch statement shall have the same value after conversion.

# Commentary

Two case labels having the same value is effectively equivalent to declaring two labels, within the same function, having the same name.

# Coding Guidelines

Some sequences of case label values might be considered to contain suspicious entries or omissions. For instance, a single value that is significantly larger or smaller than the other values (an island), or a value missing from the middle of a contiguous sequence of values (a hole). While some static analysis tools check for such suspicious values, it is not clear to your author what, if any, guideline recommendation would be worthwhile.

There may be at most one default label in a switch statement.

# Commentary

A default label is the destination of a jump for some, possible empty, set of values of the controlling expression. As such it is required to be unique (if it occurs) within a switch statement.

A bug in the terminology being used in the standard “may” => “shall”.