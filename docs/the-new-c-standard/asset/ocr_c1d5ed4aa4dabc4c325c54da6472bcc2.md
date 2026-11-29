![](bbox=[0.28, 0.05, 0.7, 0.25])

Figure 1763.2: Number of functions containing iteration-statements nested to the given maximum nesting level; for embedded [1597] (whose data was multiplied by a constant to allow comparison) and the visible form of the .c files (zero nesting depth denotes functions not containing any iteration-statements).

Table 1763.1: Occurrence of various kinds of for statement controlling expressions (as a percentage of all such expressions). Where object is a reference to a single object, which may be an identifier, a member (e.g., s.m, s->m->n, or a[expr]), assignment is an assignment expression, integer-constant is an integer constant expression, and expression denotes expressions that contain arithmetic and shift operators. Based on the visible form of the .c files.

| Abstract Form of for loop header | % |
| :--- | :--- |
| assignment ; identifier < identifier ; identifier ++ | 33.2 |
| assignment ; identifier < integer-constant ; identifier ++ | 11.3 |
| assignment ; identifier ; assignment | 7.0 |
| assignment ; identifier < expression ; identifier ++ | 3.3 |
| assignment ; identifier < identifier ; +v identifier | 2.7 |
| assignment ; identifier ++ | 2.5 |
| assignment ; identifier ++ ; assignment | 2.5 |
| assignment ; identifier <= identifier ; identifier ++ | 2.2 |
| assignment ; identifier >= integer-constant ; identifier v-- | 1.6 |
| assignment ; identifier < function-call ; identifier ++ | 1.4 |
| assignment ; identifier < identifier ; identifier ++, identifier ++ | 1.4 |
| others | 31.1 |

Table 1763.2: Occurrence of various kinds of while statement controlling expressions (as a percentage of all while statements). Where object is a reference to a single object, which may be an identifier, a member (e.g., s.m, s->m->n, or a[expr]), assignment is an assignment expression, integer-constant is an integer constant expression, and expression denotes expressions that contain arithmetic and shift operators. Based on the visible form of the .c files.

| Abstract Form of Control Expression | % | Abstract Form of Control Expression | % |
| :--- | :--- | :--- | :--- |
| others | 43.5 | expression | 2.2 |
| object | 12.2 | v object | 2.0 |
| integer | 7.0 | assignment | 1.8 |
| object = object | 6.2 | object | 1.6 |
| integer-constant | 4.7 | ! object | 1.3 |
| object < object | 4.4 | object ! = integer-constant | 1.2 |
| object > integer-constant | 4.0 | object v-- > integer-constant | 1.1 |
| object v-- | 3.2 | ! expression | 1.0 |
| assignment ! = object | 2.4 | | |

# Constraints

1764 The controlling expression of an iteration statement shall have scalar type.