the condition-satisfying elements to the new set in *parallel* requires a prefix-sum calculation for finding the appropriate offsets.

The following two kernel functions implement these steps:

# Listing 7.15: Two kernels that utilize work group functions for calculating the number of odd numbers assigned to a work group (countOdds) and for moving the odd numbers to a new array (moveOdds).

```
// File : filter_reduction.cl
inline bool predicate(int i)
{
    return i % 2;
}

// void countOdds(global int *data, int N, global int *<-
groupCount)
{
    int ID = get_global_id(0);
    int haveOdd = predicate(data[10]); // no check for ID vs N. <-
    implies OpenCL 2.0
    int totalForThisGroup = work_group_reduce_add(haveOdd);
    if (get_local_id(0)==0)
    groupCount[get_group_id(0)+1] = totalForThisGroup;
}

// void moveOdds(global int *src, int N, global int *dest. <-
global int *groupOffsets)
{
    int ID = get_global_id(0);
    int haveOdd = predicate(src[ID]);
    int localOffset = work_group_scan_exclusive_add(haveOdd);
    if(haveOdd)
    dest[ localOffset + groupOffsets[get_group_id(0)] ] = src[ID];
}
```

The filtering is based on the outcome of the predicate function (line 2), so modifying it would allow an easy adaptation of the code for other applications.

The two kernels are designed on the basis of one data element per work item. In the countOdds kernel, each work item examines its assigned array element (line 11), and the total count for the work group is determined on line 13 by calling work_group_reduce_add. A representative of the group (the one with local ID 0) proceeds to store this at an appropriate location (indexed by the group ID) in the supplied groupCounts array (line 15).

The moveOdds kernel receives the source and destination array pointers alongside the work group-specific offsets where the filtered data will be deposited. The offsets are calculated based on the groupCounts array results by having the host perform an exclusive prefix-sum (see lines 99–101 in Listing 7.16).