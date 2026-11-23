```
e.src = curr.dst;
 e.dst = head->index;
 e.weight = distance[head->index];
 HeapInsert( &que,e);
 }
 head = head->next;
 }
 }
 for(int i=0;i<count;i++)
 printf("%d to %d weight %d \\n", path[i], i , distance[i]);
}
```

# Bellman Ford Shortest Path

The bellman ford algorithm works even when there are negative weight edges in the graph. It does not work if there is some cycle in the graph whose total weight is negative.

# Example 13.14:

```
#define INF 123456789
void BellmanFordShortestPath(GraphPtr G, int src)
{
 int curr;
 int count = G->count;
 int* distance= (int*)malloc((count)*sizeof(int));
 int* path= (int*)malloc((count)*sizeof(int));
 for (int i = 0; i < count; i++)
 distance[i] = INF;
 distance[src]=0;
 for (int i = 0; i < count -1; i++)
 {
 for (int j = 0; j < count; j++)
```