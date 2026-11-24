# # Creating an incorrect Boolean expression

In real life, if we accidentally use the word or in place of and or vice versa, the person listening usually automatically corrects the meaning in their head based on context. The computer, however, does not have this ability. It always literally interprets the expression you choose. Here is a common example where many accidentally use or instead of and:

```
```cpp
int choice = 0;
while (choice == 1 || choice != 2) {
    printf("Enter your choice.\n");
    scanf("%d", &choice);
}
```
```

It should be fairly clear here that the programmer's intention was to continue reading in the choices until either 1 or 2 was chosen, since these represent the valid choices. Unfortunately, if we carefully look at the expression, what we'll notice is as follows:

If choice is equal to 1, then the expression choice == 1 is false, but the expression choice == 2 is true, since choice is 1.

In this case, since one of the clauses is true and we are taking the or of these clauses, then the whole expression is true and the loop will continue forever, since logically, no matter what value choice is, it will either NOT be 1 or NOT be 2.

What was desired in this instance was to and the two clauses.

# ## Off by One Error

Some loops start their counting variable at 0, others start it at 1. Some use a less than sign in the Boolean expression and others use a less than or equal to. Just by varying these two items, we can create four separate loops, of which, often times, only one is correct. One must be very deliberate in choosing loop boundaries to make sure that loops will work for the very small cases of the problem AND the standard cases of the problem.

Pulling from a previous example (slightly edited) from this section we have the following code which contains an off by one error:

```
```cpp
int sum = 0, i = 0;
while (i <= 100) {
    i++;
    sum += i;
}
printf("sum of 1 to 100 is %d\n", sum);
```
```