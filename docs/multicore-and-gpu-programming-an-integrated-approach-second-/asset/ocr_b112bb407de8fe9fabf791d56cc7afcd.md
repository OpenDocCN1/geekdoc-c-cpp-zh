![](bbox=[0.185, 0.115, 0.485, 0.305])

get_global_size(0) -> 6
get_global_id(1) -> 12
get_local_size(1) -> 2
get_local_id(1) -> 2
get_num_groups(0) -> 3
get_group_id(0) -> 1
get_global_offset(1) -> 10

```
size_t indexSpace []={6,4};
size_t groupSize []={2,2,4};
size_t globalOffset[]={1,10};
```

FIGURE 7.6 An example of what the highlighted work item would receive upon using the query functions shown about its position in a 2D index space. The index space, work group size, and global offset settings are also shown.

The information provided by the above functions allows the programmer to control the logic of the kernel functions with minimum effort. There is some redundancy in these functions as a number of them can be computed from others. For example, calculating the global linear ID of a work item can be done with the following code snippet:

```
size_t globalLinearID = 0;
uint numDim = get_work_dim();
while(numDim >=0)
{
    numDim--;
    globalLinearID *= get_global_size(numDim);
    globalLinearID += get_global_id(numDim) - get_global_offset(numDim->
```

The while loop above ensures that we get a proper calculation regardless of the dimensions of the NDRange. The global linear ID is equivalent to retrieving the offset of an element in an array defined as (assuming a 3D index space):

```
T workItems[ get_global_size(2) ][ get_global_size(1) ][ get_global_size(0) ];
```

The “Hello World” program in Listing 7.2 is a good starting point for illustrating the so far discussed topics, before we move into the specifics of OpenCL memory management.