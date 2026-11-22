is, k = 0, and s = 0. Now consider loop invariant (6.4). Because k = 0 by assertion (6.6) and n ≥ 1 from input specification (6.1), it follows that k ≤ n as required. Furthermore, because k = 0, it follows that k - 1 = -1, so the sum in (6.4) is empty and s = 0 as required. Loop invariant (6.4) therefore is true just before the first time the loop is entered.

Next, the inductive hypothesis step is performed. Assume that, at some stage during the execution of the code fragment, the loop invariant holds. That is, for k equal to some value k0, 0 ≤ k0 ≤ n, execution is at point D, and the assertion that holds is

D: k0 ≤ n and s = y[0] + y[1] + ... + y[k0 - 1] (6.7)

Control now passes to the test box. If k0 ≥ n, then because k0 ≤ n by hypothesis, it follows that k0 = n. By inductive hypothesis (6.7), this implies that

H: k0 = n and s = y[0] + y[1] + ... + y[n - 1] (6.8)

which is precisely the output specification (6.3).

On the other hand, if the test is k0 ≥ n? fails, then control passes from point D to point E. Because k0 is not greater than or equal to n, k0 < n and (6.7) becomes

E: k0 < n and s = y[0] + y[1] + ... + y[k0 - 1] (6.9)

The statement s ← s + y[k0] now is executed, so from assertion (6.9), at point F, the following assertion must hold:

F: k0 < n and s = y[0] + y[1] + ... + y[k0 - 1] + y[k0] = y[0] + y[1] + ... + y[k0] (6.10)

The next statement to be executed is k0 ← k0 + 1. To see the effect of this statement, suppose that the value of k0 before executing this statement is 17. Then the last term in the sum in (6.10) is y[17]. Now the value of k0 is increased by 1 to 18. The sum s is unchanged, so the last term in the sum still is y[17], which is now y[k0 - 1]. Also, at point F, k0 < n. Increasing the value of k0 by 1 means that if the inequality is to hold at point G, then k0 ≤ n. Therefore, the effect of increasing k0 by 1 is that the following assertion holds at point G:

G: k0 ≤ n and s = y[0] + y[1] + ... + y[k0 - 1] (6.11)

Assertion (6.11) that holds at point G is identical to assertion (6.7) that, by assumption, holds at point D. But point D is topologically identical to point G. In other words, if (6.7) holds at D for k = k0, then it again will hold at D with k = k0 + 1. It has been shown that the loop invariant holds for k = 0. By induction, it follows that loop invariant (6.4) holds for all values of k, 0 ≤ k ≤ n.

All that remains is to prove that the loop terminates. Initially, by assertion (6.6), the value of k is equal to 0. Each iteration of the loop increases the value of k by 1 when the statement k ← k + 1 is executed. Eventually, k must reach the value n, at which time the loop is exited and the value of s is given by assertion (6.8), thereby satisfying output specification (6.3). To review, given the input specification (6.1), it was proven that loop invariant (6.4) holds whether the loop has been executed 0, 1, or more times. Furthermore, it was proven that after n iterations the loop terminates; and when it does, the values of k and s satisfy the output specification (6.3). In other words, the code fragment of Figure 6.4 has been mathematically proven to be correct.