to 44, then the system is Big-Endian or else it is Little-Endian.

# Logic 2

In this logic we have taken the union xxx with 2 members – one is an integer x and the other is an array of 2 unsigned character, that is “ch[2]”. As in a union all data members share the same memory location, hence in this case, “ch[0]” will be accessing the 1st or low byte of “x” and “ch[1]” will be accessing the 2nd or high byte of “x”. So we can compare p.ch[0] with 1 and p.ch[1] with 44. If it matches it will be “Big-Endean”, else it will be “Little-Endean”.

# P. 14. How to find maximum number of elements present in any array?

# Solution

```
#define MAX 50
void main()
{
    float arr[MAX]={4.0,8.9,9.6,4.2};
    printf("THE MAXIMUM NO OF ELEMENT THAT
CAN BE STORED = %d",sizeof(arr)/sizeof(arr[0]));
}
```

# Explanation

The size of an array is nothing but the product of the total number of elements that it can store, with the size of the data type it belongs to. Keeping this in mind we just reverse the process by dividing the size of the total array with size of the data type which gives us the total number of elements.

The sizeof(arr) gives us the total size of the array and simultaneously sizeof(arr[0]) gives the size of the 1st element. So size of the total array, when divided with size of