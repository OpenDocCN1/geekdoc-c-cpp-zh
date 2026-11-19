```
(binaryadd (append '(0) L1) L2)
(recursiveAdd (append '(0) L1) (append '(0) L2) 0
))))
(define recursiveAdd (lambda (L1 L2 carry)
(if (null? L1)
'()
(let ((t (+ (tail L1) (tail L2) carry)))
(append (recursiveAdd (rmtail L1)
(rmtail L2)
(quotient t 2))
(list (remainder t 2)))))
))))
```

![](bbox=[0.35, 0.31, 0.65, 0.4])

# Figure 4.8. Adding two binary numbers.

In the main procedure, the procedure that is called first, we first define two local variables len1 and len2 to represent the lengths of the two binary numbers in list format. The size-n problem that the procedure is dealing with is (binaryadd L1 L2), where n is the absolute value |length(L1) - length(L2))|. The procedure exits the recursive call (stopping condition) when len1=len2, or when n=0. If len1>len2, we recursively call (binaryadd L1 L2), which means we swap the positions of L1 and L2. In other words, we always use the shorter number as the first argument. If len1<len2, we recursively call (binaryadd (append '(0) L1) L2), which means we add one 0 to the left of the shorter number, attempting to make the two numbers to be added the same length. We keep adding 0 until the two numbers have same length in their list format.

When len1=len2, we exit the main procedure and call the recursiveAdd procedure. We add a 0 to the left of both numbers to handle the situation when the addition result takes one extra bit. Again, the recursiveAdd procedure is recursive. The size-n problem that recursiveAdd is dealing with is (recursiveAdd L1, L2, carry), where n is the length of lists L1 and L2. The procedure stops when the lists become empty, or the length becomes 0. The size-(n-1) problem is (recursiveAdd (rmtail L1) (rmtail L2) (quotient t 2)), where (rmtail L) returns the list without the last element of L or having the last element of L removed. Thus, the size (length of the lists) of the problem becomes n-1. In the program, the addition of three binary bits is done in the definition of the local variable t: (let ((t (+ (tail L1) (tail L2) carry))) ...), where, the procedure (tail L) returns the last element of the list L.

The implementations of (rmtail L) and (tail L) are not given here. You are asked to complete the recursive procedures as exercises. The procedures will be recursive, and you can follow the four-step abstract approach to implement them.