```
float find_variance(int a[], int n)
{
    float mean, sum_sqrs = 0, variance, deviation;
    int i;
    mean = find_mean(a, n);
    for(i = 0; i < n; i++)
    {
        deviation = a[i] - mean;
        sum_sqrs += deviation * deviation;
    }
    variance = sum_sqrs / n;
    return variance;
}
```

```
float find_stddev(int a[], int n)
{
    float variance, stddev;
    variance = find_variance(a, n);
    stddev = sqrt(variance);
    return stddev;
}
```

```
Input-Output:
Enter the number of values
5
Enter the values of the array
3 4 5 6 7
The list of values
3 4 5 6 7
mean = 5
Variance = 2
stddev = 1.414214
```

# Explanation

In Program 8.17, the function read() is defined with two formal arguments a and n. The formal arguments represent the array name and the number of elements of the array respectively. The purpose of the function is to accept the given number of values into the array specified while calling it.

The function display() is also defined with the same two formal arguments a and n. The formal arguments represent the array name and the number of elements of the array respectively. The purpose of the function is to display the elements of the array specified while calling it.

The functions find_mean(), find_variance() and find_stddev() are to find the mean, variance and standard deviation of the elements in an array respectively. Note that all these functions are also defined with the two arguments, array name and number of elements.

Also note that the two arguments, array name and number of elements, find_stddev() in turn calls find_variance().