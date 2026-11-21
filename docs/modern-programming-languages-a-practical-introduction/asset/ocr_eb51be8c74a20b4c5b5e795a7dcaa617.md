![](bbox=[0.246, 0.153, 0.746, 0.326])

When the third activation returns to the second activation, the second activation gets the value 1 for fact(1) and sets result = 2 x 1 = 2. The following picture shows the situation just before the second activation returns. The activation record for the third activation has been popped off the stack.

![](bbox=[0.246, 0.416, 0.746, 0.596])

Finally, the second activation returns to the first. The first activation gets the value 2 for fact(2) and sets result = 3 x 2 = 6. The following picture shows the situation just before the first activation returns. The activation record for the second activation has been popped off the stack.