In this example, the base case is when the rest of the string is empty, in other words the end of the original sentence has been reached. Every time the function is called the execution of the function is interrupted by a recursive call to the function until the base case is reached. When the base case is reached, the entire function can be executed, including printing the word (in the base case, the word 'do').

Once that execution of the function is completed, the program returns to the previous version of the function in which the word was 'this', and finishes the execution by printing the word 'this'. This continues; the versions of the function are finished in the reverse order, so the program ends up printing the words from the sentence in the reverse order.

# PRACTICE 10.4

For the following function

```
recurfn.m
function outvar = recurfn(num)
% Format: recurfn(number)
if num < 0
    outvar = 2;
else
    outvar = 4 + recurfn(num-1);
end
end
```

what would be returned by the call to the function recurfn(3.5)? Think about it, and then type in the function and test it.

# Explore Other Interesting Features

+   - Other function functions and ordinary differential equation (ODE) solvers can be found using help funfun.
+   - The function function bsxfun. Look at the example in the documentation page of subtracting the column mean from every element in each column of a matrix.
+   - The ODE solvers include ode45 (which is used most often), ode23, and several others. Error tolerances can be set using the odeset function.
+   - Investigate the use of the functions narginchk and nargoutchk.
+   - The function nargin can be used not just when using varargin, but also for error-checking for the correct number of input arguments into a function. Explore examples of this.