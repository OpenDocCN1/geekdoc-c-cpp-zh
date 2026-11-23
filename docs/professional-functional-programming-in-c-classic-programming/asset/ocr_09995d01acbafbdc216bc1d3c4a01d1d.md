The call that calculates the result of 5 times 3 and outputs the result is changed as well:

```
Times3CPS(5, x => Console.WriteLine(x));
```

For a slightly more complicated example, here's a function that uses the special List<T> class to calculate the sum of all elements in the list:

```
static int SumRecursive(FCS.Coll.List<int> list) {
    return list.IsEmpty ? 0 :
        list.Head + SumRecursive(list.Tail);
}
```

The logic is the same as before for the length calculation: the sum of all elements in the list is equal to the first value plus the sum of all remaining values, with the empty list as the base case for which the sum of its elements is zero. This function is not tail recursive; the purpose of using CPS is to make the implementation tail recursive.

To begin a CPS implementation, you can once more replace the return statement in the implementation with a call to a continuation. The problem is the definition of the continuation. At any given point in the sequence, what is the “rest of the process”? If your list is (1, 2, 3, 4), you’ve started from the left and you’re now looking at element 2, the “rest of the process” would be “add 3 and 4 to my current result.” Correct, but there is no current result in the pattern used by CPS. In contrast to accumulator passing style, there is no parameter that represents the result of the calculation process directly.

What you have is a function, and from one step to the next you can modify what this function does. How do you do this? Replace it with a new function that adds some logic and then calls the old function.

Imagine the first call to the Sum function from your main program. Similar to the Times3 example, you should be able to write a call to your hypothetical CPS implementation that looks like this:

```
var list = new FCS.Coll.List<int>(1, 2, 3, 4, 5);
SumCPS(list, sum => Console.WriteLine(sum));
```

The continuation you pass into this first call expects the final result of the calculation in order to utilize it further. Inside the function SumCPS, on that first call, you need to have a recursive call to SumCPS, and you need to modify the parameters, as you’ve seen before, to make the recursion converge toward its base case. Finally, you need to take the purpose of the function into account, the actual task performed by the function, when you consider these parameter modifications.

For the list parameter, the modification is obvious: each time you get a list passed in, you check it to see whether it’s empty, which means that you’ve reached the base case. If it’s not empty, you split it into its head and its tail by accessing the respective properties. For the recursive call, you pass list.Tail as the new list, thereby iterating through the elements in the list.

For the continuation parameter, you have a function that expects the end result of the calculation, that is, the result of the calculation 1 + 2 + 3 + 4 + 5. Right now you’re on the first element, 1, which is accessible in list.Head. In order to make a modification to the continuation function, you need to define a new one that is a logical step in the chain. If the function you have expects the