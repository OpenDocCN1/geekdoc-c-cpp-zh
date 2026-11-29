# # Breadth First Search

Starting at vertex v and marking it as visited, breadth first search differs from depth first search in that all unvisited vertices adjacent to v, are visited next. Then unvisited vertices adjacent to these vertices are visited and so on. A breadth first search beginning at vertex v1 of Figure 5.24 would first visit v1 and then v2 and v3. Next vertices v4, v5, v6 and v7 will be visited and finally v8. The following program implements this algorithm.

```
```c
/* Program 70 */
#define TRUE 1
#define FALSE 0
#define MAX 8
#include "alloc.h"
#include "stdio.h"
int visited[ MAX ] ;
int q[ 8 ] ;
int front, rear ;
struct node
{
    int data ;
    struct node *next ;
};
struct node *newnode ;
main()
{
    struct node *arr[ MAX ] ;
    struct node * getnode_write ( int val ) ;
    struct node *v1, *v2, *v3, *v4, *v5, *v6, *v7, *v8 ;
    clrscr() ;
    v1 = getnode_write ( 2 ) ;
```
```

```
```c
arr[ 0 ] = v1 ;
v1 -> next = v2 = getnode_write ( 3 ) ;
v2 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 1 ) ;
arr[ 1 ] = v1 ;
v1 -> next = v2 = getnode_write ( 4 ) ;
v2 -> next = v3 = getnode_write ( 5 ) ;
v3 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 1 ) ;
arr[ 2 ] = v1 ;
v1 -> next = v2 = getnode_write ( 6 ) ;
v2 -> next = v3 = getnode_write ( 7 ) ;
v3 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 2 ) ;
arr[ 3 ] = v1 ;
v1 -> next = v2 = getnode_write ( 8 ) ;
v2 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 2 ) ;
arr[ 4 ] = v1 ;
v1 -> next = v2 = getnode_write ( 8 ) ;
v2 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 3 ) ;
arr[ 5 ] = v1 ;
v1 -> next = v2 = getnode_write ( 8 ) ;
v2 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 3 ) ;
arr[ 6 ] = v1 ;
v1 -> next = v2 = getnode_write ( 8 ) ;
v2 -> next = NULL ;
```
```

```
```c
v1 = getnode_write ( 4 ) ;
arr[ 7 ] = v1 ;
```
```