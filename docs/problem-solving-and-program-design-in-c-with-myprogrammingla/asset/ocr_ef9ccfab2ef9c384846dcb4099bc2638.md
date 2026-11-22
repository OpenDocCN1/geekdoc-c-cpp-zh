# Multiplying a List of Numbers

In a similar way, we can use a loop to compute the product of a list of numbers as shown in the next example.

The loop that follows multiplies data items together as long as the product remains less than 10,000. It displays the product calculated so far before asking for the next data value. The product is so far is updated on each iteration before executing the statement product = product * item; /* Update product */

```
/* Multiply data while product remains less than 10000 */
product = 1;
while (product < 10000) {
    printf("%d\n", product); /* Display product so far */
    printf("Enter next item: ");
    scanf("%d", &item);
    product = product * item; /* Update product */
}
```

This loop is an example of the general conditional loop presented in Table 5.1, whose pseudocode is shown below.

+   1. Initialize loop control variable.
+   2. As long as exit condition hasn't been met
+   3. Continue processing.

The product-computation loop's loop control variable is product, which is initialized to 1. Its exit condition is that product is greater than or equal to 10,000, and the steps of the loop body make up the processing mentioned in pseudocode step 3.

# Compound Assignment Operators

We have seen several instances of assignment statements of the form
variable = variable op expression;

where op is a C arithmetic operator. These include increments and decrements of loop counters

```
count_emp = count_emp + 1;
time = time - 1;
```