To understand the details, in the following continue to consider the case of \( p = 4, k = 2 \). Also, suppose our chunk size is 2, and we have two workers. We will use static, nonreverse scheduling.

# ### 3.4.4.1 Our Task List

Our main function `snowapr()` will first call `genallcombs()` which, as its name implies, will generate all the combinations of predictor variables, one combination per list element:

```
> genallcombs(4,2)
[[1]]
[1] 1

[[2]]
[1] 2

[[3]]
[1] 3

[[4]]
[1] 4

[[5]]
[1] 1 2

[[6]]
[1] 1 3

[[7]]
[1] 1 4

[[8]]
[1] 2 3

[[9]]
[1] 2 4

[[10]]
[1] 3 4
```