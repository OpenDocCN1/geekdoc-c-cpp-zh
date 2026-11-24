```
Miranda nth_prime 12
<<not enough heap space -- task abandoned>>
```

The above behaviour happens because one of the selectors requires all of its input data to be evaluated before it will return a result.

The offending selector is actually (foldr sieve []). This is somewhat surprising since the following behaves correctly:

```
Miranda ((!12) . foldr (:) []) [1..]
13
```

Thus, it is not foldr which requires the entire input to be evaluated. The culprit is actually the function sieve—this is because sieve has been defined with pattern matching on its second argument. The consequence of this is that the second argument must be evaluated as far as is necessary to determine whether it is an empty list. However this second argument is the recursive application of foldr, which entails another application of sieve and therefore triggers an evaluation of the next part of the list, and so on. This behaviour is illustrated in the hand evaluation given below:

```
(!0) (foldr sieve [] [2,3,4])
==> (!0) (sieve 2 (foldr sieve [] [3,4]))
==> (!0) (sieve 2 (sieve 3 (foldr sieve [] [4])))
==> (!0) (sieve 2 (sieve 3 (sieve 4 (foldr sieve [] []))))
==> (!0) (sieve 2 (sieve 3 (sieve 4 [])))
==> (!0) (sieve 2 (sieve 3 (4[])))
==> (!0) (sieve 2 ([3,4]))
==> (!0) ([2,3])
==> 2
```

Compare this to the following:

```
(!0) (foldr (:) [] [1,2,3])
==> (!0) ((:) 1 (foldr (:) [] [2,3]))
==> (!0) (1 : (foldr (:) [] [2,3]))
==> 1
```

In the first hand evaluation, foldr sieve [] [2,3,4] cannot produce the initial list item until the entire input list has been scanned. By contrast, the expression foldr (:) [] [1,2,3] can produce the initial item almost immediately because (:) does not require pattern matching; lazy evaluation ensures that the calculation for the rest of the list is never done.

The generalized program can be made lazy if the function sieve does not use pattern matching (which in this case was entirely unnecessary):