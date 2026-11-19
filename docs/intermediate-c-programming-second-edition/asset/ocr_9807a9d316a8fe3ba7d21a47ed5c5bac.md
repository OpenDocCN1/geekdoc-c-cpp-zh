```
for (ind = 0; ind < length - 1; ind ++)
{
 printf("%d + ", arr[ind]); }
printf("%d\n", arr[length - 1]);
}
```

However, checking before printing is inefficient because many invalid partitions have already been generated. Instead, a more efficient solution generates only valid partitions before calling printPartition. This section explains how to generate valid partitions satisfying one of the following restrictions: (1) using odd numbers only, (2) using increasing numbers, and (3) using alternating odd and even numbers.

# 15.4.1 Using Odd Numbers Only

It is more efficient if the function partition generates only partitions that meet the criteria. If only odd numbers are used, val can be an odd number only.

```
void partition(int * arr, int ind, int left)
{
 int val;
 if (left == 0)
 {
 printPartition(arr, ind);
 return;
 }
 for (val = 1; val <= left; val += 2) // odd numbers only
 {
 arr[ind] = val;
 partition(arr, ind + 1, left - val);
 }
}
```

This will generate only valid partitions. This is much more efficient than the earlier method.

# 15.4.2 Using Sequences of Increasing Numbers

To generate partitions using increasing numbers, the smallest value of val must be greater than the most recently used value stored in arr. If ind is zero, then no previously used value is stored in arr, and val can start from one.

```
void partition(int * arr, int ind, int left)
{
 int val;
 if (left == 0)
 {
 printPartition(arr, ind);
 return;
 }
 int min = 1;
 if (ind != 0)
```