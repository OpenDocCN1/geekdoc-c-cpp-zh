The function now makes another recursive call to rev(tail, {head : sofar}). This is another tail call, so the smart language system reuses the same activation record for the third activation. This time, the first parameter is nil, so the first alternative is used. Notice that the activation record needed for the first alternative is smaller—that's no problem, just leave some of it unused:

![](bbox=[0.436, 0.253, 0.59, 0.477])

As before, the return address and the link to the previous activation record are left unchanged. So when the third activation returns the value [2, 1], it returns directly to the caller of the first activation.

Knowing that a language system optimizes tail calls gives programmers a tail-call cost model. Under this model, tail calls are considerably faster than non-tail calls, and they take less memory space. In fact, the reduction in the memory space needed can ultimately be more important than the speed-up. A recursive solution that does not use tail calls may run out of memory, where an optimized tail-recursive solution does not. The tail-call cost model guides programmers toward solutions that use tail calls, even if that means making the code somewhat longer and harder to understand.

The tail-recursive rev function, as you have already seen, is much more efficient than the simple reverse. But in that example, the benefit from optimizing the tail call is minor compared with the benefit from using the :: operator instead of @. For another example, consider again this length function in ML:

```
fun length nil = 0
  | length (head :: tail) = 1 + length tail;
```

This function is deceptive, since the recursive call looks like a tail call. But don't be fooled: even though the recursive call, length tail, is the last piece of the