program stored the value 5 in seven array elements, even though array 'a' only had enough memory assigned to it to store three values. The rest of the values were stored in adjacent memory locations that did not belong to array 'a'. In this case, some of them belong to array 'a', so its contents were overwritten and destroyed. Figure 8-8 illustrates this.

# Figure 8-8

![](bbox=[0.04, 0.26, 0.9, 0.5])

How the numbers assigned to array 'a' elements overflow the array's boundaries

![](bbox=[0.04, 0.56, 0.9, 0.72])

You can see why it's important to make sure that any time you assign values to array elements, the values are written within the array's boundaries.

# Watch for Off-By-One Errors

When working with arrays, a common type of mistake is the off-by-one error. This is an easy mistake to make because array subscripts start at 0 rather than 1. For example, look at the following