# Nested data

# Miami

| Name | Age |
| --- | --- |
| John | 12 |
| Angel | 22 |

# Sao Paulo

| Name | Age |
| --- | --- |
| Anderson | 35 |
| Felipe | 36 |

Rendering nested arrays

# Getting an index

There are times that we need the index of each item when we're iterating an array. We can get the index by appending the syntax `let i = index` to the value of our `ngFor` directive, separated by a semi-colon. When we do this, ng2 will assign the current index into the variable we provide (in this case, the variable `i`).

![](bbox=[0.12, 0.72, 0.17, 0.76])

> Note that, like JavaScript, the index is always zero based. So the index for first element is 0, 1 for the second and so on...

Making some changes to our first example, adding the `let num = index` snippet like below: