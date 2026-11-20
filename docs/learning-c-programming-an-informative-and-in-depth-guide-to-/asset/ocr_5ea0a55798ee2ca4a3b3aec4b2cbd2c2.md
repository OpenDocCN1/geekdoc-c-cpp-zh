```
{
int x[35], i;
for(i=0;i<35;i++;){
cin>>x[i];
}
for(i=0;i<35;i++;){
cout<<x[i];
}
}
```

The array's declaration is stable, and storage is allocated at the moment of building itself. Because the array's size is fixed, as proven by the value of int x[35], this illustrates static memory allocation. At any point throughout the program's execution, you will be unable to adjust the shape of the array.

![](bbox=[0.24, 0.48, 0.76, 0.74])

# 8.5: Memory Allocation Prefixes

# MALLOC:

Basic memory allocation is denoted by the prefix malloc in C, and its associated malloc () function is responsible for dynamically creating single big blocks of memory with a