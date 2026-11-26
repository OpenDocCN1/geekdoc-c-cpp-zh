and COMPARE_X8 is 'TRUE'. However, when you compare the stored value of X4 against the numerical constant, they do not agree. So, when you check the value of numerical variables stored in fewer than 8 bytes, you should use the TRUNC function to create a numerical constant with the same number of bytes as the stored value.

Note that if your values are integers, you do not have to use the TRUNC function to make your comparisons.

See the listing below to confirm this:

| x4 | x8 | Compare_x8 | Compare_x4 | Compare_trunc_x4 |
|---|---|---|---|---|
| 1.23400 | 1.234 | True | False | True |