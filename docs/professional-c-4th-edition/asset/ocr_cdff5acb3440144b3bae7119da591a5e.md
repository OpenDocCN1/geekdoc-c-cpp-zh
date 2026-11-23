```
} else {
    cout << "Found a \"perfect\" score of " << *it << endl;
    return 0;
}
```

This program passes a pointer to the perfectScore() function to find_if(), which the algorithm then calls on each element until it returns true.

The following is the same call to find_if(), but using a lambda expression. It gives you an initial idea about the power of lambda expressions. Don't worry about their syntax yet; they are explained in detail later in this chapter. Note the absence of the perfectScore() function.

```
auto it = find_if(cbegin(myVector), end(myVector), [](int i) { return i >= 100; });
```

# The accumulate Algorithm

It's often useful to calculate the sum, or some other arithmetic quantity, of elements in a container. The accumulate() function—defined in <numeric>, not in <algorithm>—does just that. In its most basic form, it calculates the sum of the elements in a specified range. For example, the following function calculates the arithmetic mean of a sequence of integers in a vector. The arithmetic mean is simply the sum of all the elements divided by the number of elements.

```
double arithmeticMean(const vector<int>& nums)
{
    double sum = accumulate(cbegin(nums), cend(nums), 0);
    return sum / nums.size();
}
```

The accumulate() algorithm takes as its third parameter an initial value for the sum, which in this case should be 0 (the identity for addition) to start a fresh sum.

The second form of accumulate() allows the caller to specify an operation to perform instead of the default addition. This operation takes the form of a binary callback. Suppose that you want to calculate the geometric mean, which is the product of all the numbers in the sequence to the power of the inverse of the size. In that case, you would want to use accumulate() to calculate the product instead of the sum. You could write it like this:

```
int product(int num1, int num2)
{
    return num1 * num2;
}
```

```
double geometricMean(const vector<int>& nums)
{
    double mult = accumulate(cbegin(nums), cend(nums), 1, product);
    return pow(mult, 1.0 / nums.size()); // pow() needs <cmath>
}
```

Note that the product() function is passed as a callback to accumulate() and that the initial value for the accumulation is 1 (the identity for multiplication) instead of 0.