```
```c
ListPtr* dpHead;
int count;
} Graph;
typedef Graph* GraphPtr;
```
```

```
```c
void GraphInit(GraphPtr pgraph, int nodeCount)//one extra sentinel for ease
{
    ListPtr* dpHead = (ListPtr*)malloc((nodeCount) * sizeof(ListPtr));
    for(int i=0; i<=nodeCount; i++)
        dpHead[i] = NULL;
    pGraph->dpHead = dpHead;
    pGraph->count = nodeCount;
}
```
```

```
```c
int GraphInsert(GraphPtr G, int src, int dst, int weight)
{
    ListPtr temp = (ListPtr)malloc(sizeof(ListNode));
    temp->weight = weight;
    temp->index = dst;
    temp->next = G->dpHead[src];
    G->dpHead[src] = temp;
    return 1;
}
```
```

```
```c
void UndirectedGraphInsert(GraphPtr G, int src, int dst, int weight)
{
    GraphInsert( G, src, dst, weight);
    GraphInsert( G, dst, src, weight);
}
```
```

```
```c
void GraphPrint(GraphPtr G)
{
    int count = G->count, index;
    for (index = 0; index < count; index++)
    {
        ListPtr head = G->dpHead[index];
```
```