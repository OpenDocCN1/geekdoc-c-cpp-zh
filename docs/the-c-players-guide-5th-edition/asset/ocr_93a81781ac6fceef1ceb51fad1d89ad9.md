![](bbox=[0.28, 0.07, 0.88, 0.35])

**i1** contains a **2**, while the **string** and **int[]** are allocated on the heap, with **s1** and **a1** containing references to those things. **i2**, **s2**, and **a2** have not been assigned a value yet, but that is the next set of lines:

```
```
i2 = i1;
s2 = s1;
a2 = a1;
```
```

This next part is tricky. For all three, assigning one value to another works similarly: the variable's *contents* are copied from the source to the target variable. For the integers **i1** and **i2**, **i2** ends up containing its own copy of the number **2**. But for **s1**/**s2** and **a1**/**a2**, this copies the *reference* from source to target. That is worth restating: the references are copied, not the entire chunk of data! **s1** and **s2** each have their own **string** references, but they are both references to the *same thing*. The same is true of **a1** and **a2**.

![](bbox=[0.28, 0.6, 0.88, 0.88])

There is still only one occurrence of the string "Hello" on the heap, and only one **int** array on the heap, even though we have two variables with a reference to each.

The final two lines illustrate this important difference more starkly: