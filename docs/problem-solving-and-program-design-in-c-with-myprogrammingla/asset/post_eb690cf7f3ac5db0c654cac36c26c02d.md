
## FIGURE 13.8 Stack and Heap After Program Fragment in Fig. 13.7.

![](img/944e01ebbdc28f505e9d5f582696b394_735_0.png)

string1, an array of integers accessed through array_of_nums, and an array of planets accessed through array_of_planets. Figure 13.8 shows memory as we reach the end of the fragment in Fig. 13.7.

## Returning Cells to the Heap

Execution of a call to the function free returns memory cells to the heap so they can be reused later in response to calls to calloc and malloc. For example,

```
free(lept);
```

returns to the heap the cell whose address is in lept, that is, the cell in which we stored a 'q' (see Fig. 13.5);

```
free(planetp);
```

returns the entire structure pointed to by planetp.

Often, more than one pointer points to the same memory block. For example, the following statements result in the situation pictured in Fig. 13.9.

## FIGURE 13.9 Multiple Pointers to a Cell in the Heap

![](img/944e01ebbdc28f505e9d5f582696b394_736_0.png)

```
double *xp, *xcopy;
xp = (double *)malloc(sizeof (double));
*xp = 49.5;
xcopy = xp;
free(xp);
. . .
```

After the call to free, the cell containing 49.5 may be allocated as part of another structure. Pointer xcopy should not be used to reference the cell after it is freed, or errors can result. Make sure you have no further need for a particular memory block before you free it.

## EXERCISES FOR SECTION 13.2

### Self-Check

Consider Fig. 13.5. Write statements to accomplish the following:

- 1. Print the character accessed through lept.
- 2. Scan a new value into the location whose value is currently 307.
- 3. Store the value "Uranus" in the name component of the structure.
- 4. Store in nump the address of a dynamically allocated array of 12 integers, and initialize all the array elements to zero.
- 5. Store in lept the address of a 30-character dynamically allocated string variable.

## 13.3 Linked Lists

linked list a sequence of nodes in which each node but the last contains the address of the next node

A linked list is a sequence of nodes in which each node is linked, or connected, to the node following it. Linked lists are like chains of children’s “pop beads,” where each bead has a hole at one end and a plug at the other (see Fig. 13.10). We can connect the beads in the obvious way to form a chain and easily modify it. We can remove the color bead by disconnecting the two beads at both its

## FIGURE 13.10 Children's Pop Beads in a Chain

![](img/944e01ebbdc28f505e9d5f582696b394_737_0.png)

ends and reattaching this pair of beads, add a new bead by connecting it to the bead at either end of the chain, or break the chain somewhere in the middle (between beads A and B) and insert a new bead by connecting one end to bead A and the other end to bead B. The following is a linked list of three nodes. In all nodes but the last, the linkp component contains the address of the next node in the list.

![](img/944e01ebbdc28f505e9d5f582696b394_737_1.png)

## Structures with Pointer Components

To construct a dynamic linked list, we will need to use nodes that have pointer components. Because we may not know in advance how many elements will be in our lists, we can allocate storage for each node as needed and use its pointer component to connect it to the next node. A definition of a type appropriate for a node of the linked list pictured earlier is

```
typedef struct node_s {
    char current[3];
    int volts;
    struct node_s *linkp;
} node_t;
```

When defining a structure type in C, we have the option of including a structure tag when defining node_s after the reserved word struct. Then the phrase struct node_s is an alternative name for type node_t. Here we use the type struct node_s * in the declaration of one component to indicate that the linkp component of our node points to another node of the same type. We use struct node_s * rather than node_t * because the compiler has not yet seen the name node_t.

## FIGURE 13.11 Multiple Pointers to the Same Structure

![](img/944e01ebbdc28f505e9d5f582696b394_738_0.png)

We can allocate and initialize the data components of two nodes as follows:

```
node_t *n1_p, *n2_p, *n3_p;
n1_p = (node_t *)malloc(sizeof (node_t));
strcpy(n1_p->current, "AC");
n1_p->volts = 115;
n2_p = (node_t *)malloc(sizeof (node_t));
strcpy(n2_p->current, "DC");
n2_p->volts = 12;
```

If we then copy the pointer value of n2_p into n3_p,

```
n3_p = n2_p;
```

we will have the memory values shown in Fig. 13.11.

We can compare two pointer expressions using the equality operators == and !=. The following conditions are all true for our node_t * variables n1_p, n2_p, and n3_p.

```
n1_p != n2_p n1_p != n3_p n2_p == n3_p
```

## Connecting Nodes

One purpose of using dynamically allocated nodes is to enable us to grow data structures of varying size. We accomplish this by connecting individual nodes.

If you look at the nodes allocated in the last section, you will see that their linkp components are undefined. Because the linkp components are of type node_t *, they can be used to store a memory cell address. The pointer assignment statement

```
n1_p->linkp = n2_p;
```

copies the address stored in n2_p into the linkp component of the node accessed through n1_p, thereby connecting the white and light-colored nodes as pictured in Fig. 13.12.

We now have three ways to access the 12 in the volts component of the second node: The two references that were also valid in Fig. 13.11.

```
n2_p->volts
```

and

```
n3_p->volts
```

as well as one through the linkp pointer just assigned:

```
n1_p->linkp->volts
```

In Table 13.2, we analyze this third reference a section at a time.

The linkp component of our structure with three access paths is still undefined, so we will allocate a third node, storing its pointer in this link. Then we will initialize the new node's data components.

```
n2_p->linkp = (node_t *)malloc(sizeof (node_t));
strcpy(n2_p->linkp->current, "AC");
n2_p->linkp->volts = 220;
```

Now we have the three-node linked list shown in Fig. 13.13.

However, we still have an undefined linkp component at the end. Clearly, we cannot continue allocating nodes indefinitely.

| Section of Reference | Meaning |
| :--- | :--- |
| `n1_p->linkp` | Follow the pointer in n1_p to a structure and select the linkp component. |
| `linkp->volts` | Follow the pointer in the linkp component to another structure and select the volts component. |

![](img/944e01ebbdc28f505e9d5f582696b394_739_1.png)

![](img/944e01ebbdc28f505e9d5f582696b394_740_0.png)

empty list a list of no nodes; represented in C by the pointer NULL, whose value is zero

list head the first element in a linked list

At some point our list must end, and we need a special value to mark the end showing that the linked list of nodes following the current node is empty. In C, the **empty list** is represented by the pointer NULL, which we will show in our memory diagrams as a diagonal line through a pointer variable or component. Executing the assignment

```
n2_p->linkp = NULL;
```

marks the end of the data structure pictured in Fig. 13.14, a complete linked list whose length is three. The pointer variable n1_p points to the first list element, or **list head**. Any function that knows this address in n1_p would have the ability to access every element of the list.

## Advantages of Linked Lists

A linked list is an important data structure because it can be modified easily. For example, a new node containing DC 9 can be inserted between the nodes DC 12 and AC 220 by changing only one pointer value (the one from DC 12) and setting the pointer from the new node to point to AC 220. This means of modifying a linked list works regardless of how many elements are in the list. The list shown in Fig. 13.15 is after the insertion; the new pointer values are shown in color.

Similarly, it is quite easy to delete a list element. Only one pointer value within the list must be changed, specifically, the pointer that currently points to the element

![](img/944e01ebbdc28f505e9d5f582696b394_740_1.png)
