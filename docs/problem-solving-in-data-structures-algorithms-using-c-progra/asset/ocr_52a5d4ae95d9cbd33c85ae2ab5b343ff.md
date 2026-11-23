```
if (arr[left] % 2 == 0 )
{
    left++;
}
else if(arr[right] % 2 == 1)
{
    right--;
}
else
{
    swap(&arr[left], &arr[right]);
    left++;
    right--;
}
}
}
```

# # Stock purchase-sell problem

Given an array, whose nth element is the price of the stock on nth day. You are asked to buy once and sell once, on what date you will be buying and at what date you will be selling to get Max profit.

Or Given an array of numbers, you need to maximize the difference between two numbers, such that you can subtract the number, which appear before form the number that appear after it.

First approach: Brute force, for each element in array find if there is some other element whose difference is maximum. This is done using two for loop, first loop to select, buy date index and the second loop to find its selling date entry.

The Time Complexity is O(n^2) and Space Complexity is O(1)

Second approach: Another clever solution is to keep track of the smallest value seen so far from the start. At each point, we can find the difference and keep track of the maximum profit. This is a linear solution.