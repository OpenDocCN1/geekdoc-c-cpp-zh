| X1 | X2 | X3 | Y | Z | Sum_vars | Average |
|---|---|---|---|---|---|---|
| 1 | 2 | 3 | 4 | 5 | 15 | 3 |
| 9 | . | 8 | 7 | 6 | . | . |
| 8 | 8 | 8 | 8 | 8 | 40 | 8 |

# Functions That Compute Sums, Means, and Medians

**Function:** MEAN

**Purpose:** To compute the mean (average) of the non-missing values of a list of numeric values.

**Syntax:** MEAN (<cof> numeric-values)

numeric-values is either a list of numeric values (numeric variables or numbers), separated by commas, or a list of variables in the form BASE_n-BASE_m (e.g., X1-X5). If the latter style is used, you must place the word "of" before the list. Note that this function computes the mean only of the non-missing values in the list. If all numeric values in the list have missing values, the result is a missing value.

# Examples

For these examples, X = 5, Y = ., Z = 7, X1 = 1, X2 = 2, X3 = 3, X4 = .

| Function | Returns |
|---|---|
| MEAN (X, Y, Z) | 6 |
| MEAN (OF X1-X4) | 2 |
| MEAN (10, 20, ., ., 30, 40, 50) | 30 |
| MEAN (OF X1-X4, Y, Z) | 3.25 |

See Program 7.3 for an example.