Let's trace this function with an original n of 4.

Call 1: n is 4. Because n is not 0, the else branch is taken. The Return statement cannot be completed until the recursive call to Factorial with n – 1 as the argument has been completed.

Call 2: n is 3. Because n is not 0, the else branch is taken. The Return statement cannot be completed until the recursive call to Factorial with n – 1 as the argument has been completed.

Call 3: n is 2. Because n is not 0, the else branch is taken. The Return statement cannot be completed until the recursive call to Factorial with n – 1 as the argument has been completed.

Call 4: n is 1. Because n is not 0, the else branch is taken. The Return statement cannot be completed until the recursive call to Factorial with n – 1 as the argument has been completed.

Call 5: n is 0. Because n equals 0, this call to the function returns, sending back 1 as the result.

Call 4: The Return statement in this copy can now be completed. The value to be returned is n (which is 1) times 1. This call to the function returns, sending back 1 as the result.

Call 3: The Return statement in this copy can now be completed. The value to be returned is n (which is 2) times 1. This call to the function returns, sending back 2 as the result.

Call 2: The Return statement in this copy can now be completed. The value to be returned is n (which is 3) times 2. This call to the function returns, sending back 6 as the result.

Call 1: The Return statement in this copy can now be completed. The value to be returned is n (which is 4) times 6. This call to the function returns, sending back 24 as the result.

Because this is the last of the calls to Factorial, the recursive process is over. The value 24 is returned as the final value of the call to Factorial with an argument of 4.

FIGURE 13.3 summarizes the execution of the Factorial function with an argument of 4.

Let's organize what we have done in these two solutions into an outline for writing recursive algorithms.

+   1. Understand the problem. (We threw this in for good measure; it is always the first step.)

![](bbox=[0.35, 0.64, 0.82, 0.95])