Next, we get to the function call Max3(a+b, a+c, a+d). First, we allocate memory for the Max3 function, making space for the formal parameters a, b, and c, which are completely separate from the a, b, c and d in main:

![](bbox=[0.22, 0.17, 0.62, 0.28])

Next, we evaluate the VALUES of the three actual parameters in main. a+b in main is currently 11. a+c in main is currently 9 and a+d in main is currently 12. It is these three values, 11, 9 and 12, respectively that get copied into the corresponding formal parameters (a, b and c) in Max3:

![](bbox=[0.22, 0.39, 0.62, 0.5])

Now, control goes to Max3. As Max3 runs, the first two clauses of the if statement evaluate to false, so the function returns the value of c, 12. This value is returned to main and assigned to the variable max1:

![](bbox=[0.22, 0.58, 0.45, 0.69])

Once we return to main, the next line of code to execute is max2 = Max3(b+c, b+d, c+d);

We repeat the same steps. This time the values of the actual parameters are 14, 17 and 15, respectively. Thus, the picture right after the actual parameter values are copied into the formal parameters of Max3 is:

![](bbox=[0.22, 0.83, 0.62, 0.94])