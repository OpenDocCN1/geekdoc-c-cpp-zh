Notice that this procedure allows you to choose which row or column you want to use to evaluate the determinant.

# EXAMPLE 6.31

Evaluate 
| 2  4  -4 |
| 5  8   1 |.
|-6 -3   7 |

**SOLUTION** We will evaluate this determinant by using, or expanding, on the second row. (We picked this row because we found the cofactor of the last two elements in Example 6.30.) The cofactor of 5 is $(-1) \begin{vmatrix} 4 & -4 \\ -3 & 7 \end{vmatrix} = (-1)(28 - 12) = -16$. The cofactor of 8 is -10 and the cofactor of 1 is -18. So, the value of this determinant is


| 2  4  -4 |
| 5  8   1 | = 5(-16) + 8(-10) + 1(-18)
|-6 -3   7 |

= -80 + -80 + -18
= -178

# EXAMPLE 6.32

Evaluate 
| 2  1  -5  -2 |
| 1  0   4   5 |.
| 7  2   1   0 |
| 5  0  -3   2 |

**SOLUTION** Since we can select any row or column, let's select the one that has the most zeros. The second column of this determinant has two zeros, so we shall use column 2 to evaluate it.


| 2  1  -5  -2 |   | 1  4  5 |   | 2  -5  -2 |
| 1  0   4   5 | = -1| 7  1  0 | + 0| 7  1  0 |
| 7  2   1   0 |   | 5 -3  2 |   | 5 -3  2 |
| 5  0  -3   2 |

-2| 2  -5  -2 | + 0| 2  -5  -2 |
  | 1   4   5 |    | 1   4   5 |
  | 5  -3   2 |    | 7   1   0 |

= -1| 1  4  5 | - 2| 2  -5  -2 |
    | 7  1  0 |    | 1  4  5 |
    | 5 -3  2 |    | 5 -3  2 |

Now we need to evaluate each of these 3 x 3 determinants. We will evaluate the first determinant along column three.