Now it's time to get back to the difference between left and right folding. Have another look at a simple sum calculation:

```
Func<int, int, int> acc = (r, x) => r + x;
var sum = Functional.Foldl(acc, 0, Enumerable.Range(1, 5));
```

As you know, the function calls the accumulator first with the start value and the first value from the list. Then it calls the accumulator again, with the result from the first time and the next value from the list. The overall result of the calculation is this:

```
acc(acc(acc(acc(acc(0, 1), 2), 3), 4), 5)
```

Obviously, the sequence of numbers is added up in a particular order — from left to right. In this case where all numbers are being added, the order doesn't actually matter, because the operator in question, the addition operator, is associative.

Using right folding, the expression changes to this:

```
acc(1, acc(2, acc(3, acc(4, acc(5, 0)))))
```

If the operation that is being applied by the accumulator is non-associative, then it is important to have the choice between left and right folding.

From a technical point of view, there are two differences between left and right folding. First, the sequence of applying the accumulator starts from the end of the sequence that is being passed in. Second, the order of parameters passed in to the accumulator changes — with left folding, the result of previous computation was passed first, with right folding it's passed second. The second point is really more a convention than a necessity, but since that convention is being followed in the vast majority of right folding implementations, this book follows it as well.

FCSLib implements `FoldR` on the basis of `FoldL` and another helper function called `Reverse`. Here are these two functions:

```
public static IEnumerable<T> Reverse<T>(IEnumerable<T> source) {
    FCSColl.List<T> stack = FCSColl.List<T>.Empty;
    foreach (T item in source) {
        stack = stack.Cons(item);
    }
    while (stack != FCSColl.List<T>.Empty) {
        yield return stack.Head;
        stack = stack.Tail;
    }
}
```

```
public static R FoldR<T, R>(Func<T, R, R> accumulator, R startVal,
    IEnumerable<T> list) {
    return Foldl((x, r) => accumulator(x, r), startVal,
        Functional.Reverse(list));
}
```