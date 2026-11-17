```
left = mid + 1; // Search the right half
}
else
{
right = mid - 1; // Search the left half
}
}
return -1; // Element not found
}
...
```

Binary search works on sorted arrays and divides the search space in half at each step, leading to logarithmic time complexity. It's much faster than linear search for large datasets but requires the array to be sorted initially.

# 2. Sorting Algorithms: