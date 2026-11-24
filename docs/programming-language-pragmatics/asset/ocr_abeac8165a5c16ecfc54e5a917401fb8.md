Lazy evaluation, implemented automatically, gives us the advantage of normal-order evaluation (not evaluating unneeded subexpressions) while running within a constant factor of the speed of applicative-order evaluation for expressions in which everything is needed. The trick is to tag every argument internally with a “memo” that indicates its value, if known. Any attempt to evaluate the argument sets the value in the memo as a side effect, or returns the value (without recalculating it) if it is already set.

# EXAMPLE 11.57
Avoiding work with lazy evaluation

```
(define f
  (lambda ()
    (let ((done #f)
          (memo '())) ; memo initially unset
      (if memo
          (code lambda () (* 3 4))) ; if memo is set, return it
      (begin
        (set! memo (code)) ; remember value
        (set! done #t) ; note that we set it
        memo)))))
...
(double (f))
==> (* (f) (f))
==> (* 12 (f)) ; first call computes value
==> (* 12 12) ; second call returns remembered value
==> 24
```

Here ( * 3 4) will be evaluated only once. While the cost of manipulating memos will clearly be higher than that of the extra multiplication in this case, if we were to replace ( * 3 4) with a very expensive operation, the savings could be substantial.

Lazy evaluation is particularly useful for “infinite” data structures, as described in Section 6.6.2. It can also be useful in programs that need to examine only a prefix of a potentially long list (see Exercise 11.10). Lazy evaluation is used for all arguments in Miranda and Haskell. It is available in Scheme through explicit

# DESIGN & IMPLEMENTATION

11.4 Lazy evaluation

One of the beauties of a purely functional language is that it makes lazy evaluation a completely transparent performance optimization: the programmer can think in terms of nonstrict functions and normal-order evaluation, counting on the implementation to avoid the cost of repeated evaluation. For languages with imperative features, however, this characterization does not hold: lazy evaluation is not transparent in the presence of side effects.