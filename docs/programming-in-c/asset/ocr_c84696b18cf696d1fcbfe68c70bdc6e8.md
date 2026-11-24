# ITERATION USING if

Before we look at loop constructs, let us consider an example to see the need for repetitive calculations and how it can be carried out with the concepts we already know. Assume that we want to find the sum of the first 10 natural numbers 1 to 10. This can be achieved through successive addition; i.e., first we initialize the sum to 0 and then add 1 to the sum. Next, we add 2 to the sum, then 3, and so on till we add 10 to the sum. Thus, by repeated addition 10 times we have found the sum of the first ten natural numbers.

The algorithm below summarizes the steps involved to find the sum of first 10 natural numbers.

```
Sum_OF_First_Ten_Natural_Numbers (unsigned int I)
Step 1: sum = 0
Step 2: I = 1
Step 3: if I <= 10 perform the following operations
    sum = sum + I;
    I=I+1;
Step 4: print the sum.
Step 5: End.
```

Let us analyze how the algorithm works.

At the beginning, before we enter Step 3, sum = 0 and I = 1.

since I <= 10

sum will be equal to sum + I

i.e., sum = 0 + I = 1

I = I + 1, i.e., I = 2

Now the program goes to step 3 again with I = 2 & sum = 1.

# Second iteration

Since I <= 10
sum = sum + I
sum was 1 & I is 2
sum = 1 + 2 = 3
Next, I will be incremented to 3

# Third iteration

Step 3 is approached with I = 3 sum = 3
since I <= 10
sum = sum + I = (1+2)+3
I = 4
.
.
.