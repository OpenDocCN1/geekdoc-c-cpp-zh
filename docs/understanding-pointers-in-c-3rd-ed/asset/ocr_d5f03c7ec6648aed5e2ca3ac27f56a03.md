```
while ( p != NULL )
{
   printf ( "%d", p->data ) ;
   p = p->next ;
}
}
```

# Output

75
90

# Explanation

The structure comprises of an integer data and two struct pointers, previous and next. The malloc( ) allocate 2 blocks of memory starting at addresses 4002 and 5002 as per Figure 4.20. The whole arrangement can be thought of as a chain of 2 structures. As the variable names suggest, previous of p, assigned NULL, indicates there is no structure prior to the one at p. next of p stores the address of the structure at q. Similarly, previous of q points to the structure preceding it in the chain, which is present at p, and next of q is assigned NULL, signifying that there are no more structures after the one at q. This arrangement is nothing but a 'doubly linked list'.

![](bbox=[0.54, 0.18, 0.97, 0.47])

Figure 4.20

The body of the while loop is executed subject to the condition that p is not equal to NULL, i.e. 0. Since p contains 4002, this condition is satisfied for the first time, hence p->data, which is 75, gets outputted. Next p is assigned p->next, which is equal to 5002. This is as good as shifting p so that it now points to the next node. Since p now contains 5002, the condition in the loop would once again be satisfied, and this time around the printf( ) prints out 90. In the next statement p->next is assigned to p. But this time p->next contains 0 (NULL), so p is assigned the value 0. The condition in while now fails, and the program is terminated.

```
(14) #include "alloc.h"
main()
{
   struct node
   {
      int data ;
      struct node *next ;
```