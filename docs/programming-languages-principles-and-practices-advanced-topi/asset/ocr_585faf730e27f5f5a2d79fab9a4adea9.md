![](bbox=[0.26, 0.12, 0.74, 0.28])

Figure 3.8 Box and pointer notation for the list L = ((a b) c (d))

A box and pointer diagram is useful for interpreting the list operations: The car operation represents following the first pointer, while the cdr operation represents following the second pointer. Thus, for the L of Figure 3.8, (car (car L)) = a, (cdr (car L)) = (b), and (car (cdr (cdr L))) = (d).

All the basic list manipulation operations can be written as functions using the primitives car, cdr, cons, and null?. The last function is a predicate that returns true if its list argument is empty, or false otherwise. For example, an append operation that returns the appended list of two lists can be written as follows:

```
(define append (lambda (L M)
 (if (null? L) M
 (cons (car L) (append (cdr L) M)))))
```

and a reverse operation is as follows:

```
(define reverse (lambda (L)
 (if (null? L) '()
 (append (reverse (cdr L)) (list (car L)))))
```

In the reverse function, we use the primitive function list, which makes a list of one or more items:

```
> (list 2 3 4)
(2 3 4)
> (list '(a b) '(c d))
((a b) (c d))
```

In fact, in the reverse function, we could have used (cons (car L) '()) instead of (list (car L)), since (list a) is the same as (cons a '()).³

³A primitive is a built-in procedure that is implemented at a lower level. Most built-in procedures required by the Scheme standard are primitives, so we will not emphasize this distinction.
Actually, append and reverse are also really built-in primitives, although as we have seen, they could be implemented in Scheme itself.