class make it easy to choose an element from a set and then determine what's left over. All you need is the following code:

```
int element = set.first();
Set<int> rest = set - element;
```

The first method returns the element of the set that appears first in its iteration order, and the expression involving the overloaded – operator produces the set that contains every element in set except the value of element. The fact that element is first in iteration order is not really important here. All you really need is some way to choose some element and then to create a smaller set by removing the element you selected from the original set.

# The inclusion/exclusion pattern

Making the set smaller, however, is not enough to solve this problem. The code to divide a set into an element and the rest of the set will come up again in many recursive applications and is part of a general programming pattern for working with the Set class. Structurally, you know that subsetSumExists must call itself recursively on the smaller set now stored in the variable rest. What you haven't yet determined is how the solution to these recursive subproblems will help you solve the original.

The key insight you need to solve this problem is that there are two ways that you might be able to produce the desired target sum after you have identified a particular element. One possibility is that the subset you're looking for includes that element. For that to happen, it must be possible to take the rest of the set and produce the value target - element. The other possibility is that the subset you're looking for excludes that element, in which case it must be possible to generate the value target using only the leftover set of elements. This insight is enough to complete the implementation of subsetSumExists, as follows:

```
bool subsetSumExists(Set<int> & set, int target) {
    if (set.isEmpty()) {
        return target == 0;
    } else {
        int element = set.first();
        Set<int> rest = set - element;
        return subsetSumExists(rest, target)
            || subsetSumExists(rest, target - element);
    }
}
```

Because the recursive strategy subdivides the general case into one branch that includes a particular element and another that excludes it, this strategy is sometimes