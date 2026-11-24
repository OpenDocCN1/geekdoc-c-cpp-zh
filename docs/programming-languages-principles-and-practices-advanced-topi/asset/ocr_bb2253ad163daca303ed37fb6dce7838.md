is an appropriate one. We show conditions (a) and (b) in turn:

(a) We must show that W and i > 0 -> wp(sum := sum + i ; i := i - 1, W). First, we have
wp(sum := sum + i ; i := i - 1, W)
= wp(sum := sum + i ; i := i - 1, sum = (i + 1) + ... + n
and i >= 0)
= wp(sum := sum + i, wp(i := i - 1, sum = (i + 1) + ... + n
and i >= 0))
= wp(sum := sum + i, sum = ((i - 1) + 1) + ... + n
and i - 1 >= 0)
= (sum + i = i + ... + n and i - 1 >= 0)
= wp(i := sum + i , sum = i + ... + n and i - 1 >= 0)
= (sum + i = i + ... + n and i - 1 >= 0)
= (sum = (i + 1) + ... + n and i - 1 >= 0)

Now (W and i > 0) -> (W and i - 1 >= 0), since
W and i > 0 = (sum = (i + 1) + ... + n and i >= 0 and i > 0)
= (sum = (i + 1) + ... + n and i >= 0 and i > 0) ->
(W and i - 1 >= 0)

Thus, W is a loop invariant.

(b) We must show that (W and (i <= 0)) -> (sum = 1 + ... + n).
But this is clear:
W and (i <= 0) = (sum = (i + 1) + ... + n and i >= 0 and i <= 0)
= (sum = (i + 1) + ... + n and i = 0)
= (sum = 1 + ... + n and i = 0)

It remains to show that conditions just prior to the execution of the loop imply the truth of W. We do
this by showing that n > 0 -> wp(i := n ; sum := 0, W). We have
wp(i := n ; sum := 0, W)
= wp(i := n, wp(sum := 0, sum = (i + 1) + ... + n and i >= 0))
= wp(i := n, 0 = (i + 1) + ... + n and i >= 0)
= (0 = (n + 1) + ... + n and n >= 0)
= (0 = 0 and n >= 0)
= (n >= 0)

and of course n > 0 -> n >= 0. In this computation we used the property that the sum (i + 1) + ... + n with
i >= n is 0. This is a general mathematical property: Empty sums are always assumed to be 0. We also note
that this proof uncovered an additional property of our code: It works not only for n > 0, but for n >= 0
as well.

This concludes our discussion of proofs of programs. A few more examples will be discussed in
the exercises.

In fact, we should also prove termination of the loop, but we ignore this issue in this brief discussion. Proving correctness while
assuming termination is called proving partial correctness, which is what we are really doing.