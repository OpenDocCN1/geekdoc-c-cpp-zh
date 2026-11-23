![](bbox=[0.116, 0.092, 0.55, 0.338])

Now finally max heap is created by inserting new node.

# Example 11.3:

```
void HeapInsert(PtrHeap pHeap,int value)
{
    pHeap->>Array[pHeap->>Size]=value;
    ProclateUp(pHeap->>Array,pHeap->>Size);
    pHeap->Size++;
}
```

```
void ProclateUp(int *arr,int position)
{
    int parent=(position - 1)/2;
    if(position != 0)
    {
        if(arr[parent] > arr[position])
        {
            int temp = arr[position];
            arr[position] = arr[parent];
            arr[parent] = temp;
            ProclateUp(arr,parent);
        }
    }
}
```