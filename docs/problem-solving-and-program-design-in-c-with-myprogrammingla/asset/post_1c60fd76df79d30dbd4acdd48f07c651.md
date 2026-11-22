
## FIGURE 13.32 Building an Ordered List Through Insertions and Deletions

```c
/*
 * Program that builds an ordered list through insertions and then modifies
 * it through deletions.
 */

typedef struct list_node_s {
    int key;
    struct list_node_s *restp;
} list_node_t;

typedef struct {
    list_node_t *headp;
    int size;
} ordered_list_t;

list_node_t *insert_in_order(list_node_t *old_listp, int new_key);
void insert(ordered_list_t *listp, int key);
int delete(ordered_list_t *listp, int target);
void print_list(ordered_list_t list);

#define SENT -999

int
main(void)
{
    int next_key;
    ordered_list_t my_list = {NULL, 0};

    /* Creates list through in-order insertions */
    printf("Enter integer keys--end list with %d\n", SENT);
    for (scanf("%d", &next_key);
        next_key != SENT;
        scanf("%d", &next_key)) {
        insert(&my_list, next_key);
    }

    /* Displays complete list */
    printf("\nOrdered list before deletions:\n");
    print_list(my_list);
```

## FIGURE 13.32 (continued)

```c
/* Deletes nodes as requested */
printf("\nEnter a value to delete or %d to quit> ", SENT);
for ( scanf( "%d", &next_key );
next_key != SENT;
scanf( "%d", &next_key ) )
if ( delete( &my_list, next_key ) ) {
printf( "\n%d deleted. New list: \n", next_key );
print_list( my_list );
} else {
printf( "\nNo deletion. %d not found \n", next_key );
}
}
return ( 0 );
}
```

Enter integer keys--end list with -999
5 8 4 6 -999
Ordered list before deletions:
size = 4
list = 4
5
6
8

Enter a value to delete or -999 to quit> 6
6 deleted. New list:
size = 3
list = 4
5
8

Enter a value to delete or -999 to quit> 4
4 deleted. New list:
size = 2
list = 5
8

Enter a value to delete or -999 to quit> -999

## Algorithm for insert_in_order

- 1. if the list is empty    /* simple case 1 */
  2. The new list is just a new node containing the new key and an empty
     `restp` component.
- else if the key to insert should precede    /* simple case 2 */
  the list's first node
- 3. The new list is a new node containing the new key and with the old
   list as the `restp` component.
- else    /* recursive step */
- 4. The new list starts with the first value of the old list. The `restp` component
   is the rest of the old list with the new node correctly inserted.

Figure 13.33 illustrates the three possibilities, and Fig. 13.34 shows the implementation.

## FIGURE 13.33 Cases for Recursive Function insert_in_order

![](img/944e01ebbdc28f505e9d5f582696b394_762_0.png)

## FIGURE 13.34 Function Insert and Recursive Function insert_in_order

```c
/*
 * Inserts a new node containing new_key in order in old_list, returning as
 * the function value a pointer to the first node of the new list
 */
list_node_t *
insert_in_order(list_node_t *old_listp, /* input/output */
                int new_key) /* input */
{
   list_node_t *new_listp;

   if (old_listp == NULL) {
     new_listp = (list_node_t *)malloc(sizeof(list_node_t));
     new_listp->key = new_key;
     new_listp->restp = NULL;
   } else if (old_listp->key >= new_key) {
     new_listp = (list_node_t *)malloc(sizeof(list_node_t));
     new_listp->key = new_key;
     new_listp->restp = old_listp;
   } else {
     new_listp = old_listp;
     new_listp->restp = insert_in_order(old_listp->restp, new_key);
   }

   return (new_listp);
}

/*
 * Inserts a node in an ordered list.
 */
void
insert(ordered_list_t *listp, /* input/output - ordered list */
       int key) /* input */
{
   ++(listp->size);
   listp->headp = insert_in_order(listp->headp, key);
}
```

For function delete, we need to traverse the list until we find the node to delete. Always on the lookout for an opportunity to reuse code previously developed and tested, we might expect that our function search from Fig. 13.22 would provide a good starting point. Let's consider the result of applying the algorithm of search's for loop to our longest ordered list in search of the value 6 to delete.

```c
for (cur_nodep = headp;
     cur_nodep != NULL && cur_nodep->digit != target;
     cur_nodep = cur_nodep->restp) {
```

At loop exit, our memory status will be

![](img/944e01ebbdc28f505e9d5f582696b394_764_0.png)

This memory status is a good news/bad news situation. The good news is that we did find the node to delete. The bad news is that we have no way of accessing the node whose restp component will need to be changed to carry out the deletion! Clearly, what we really need to search for is not the node we wish to delete, but rather the node that precedes the node we wish to delete. This immediately suggests that deleting the list's first node is a special case, leading us to the initial algorithm that follows.

## Initial Algorithm for delete

- 1. if target is found in the list's first node
- 2. Copy headp into to_free.
- 3. Change headp to point to rest of list.
- 4. Free to_free's memory block.
- 5. Decrement list size.
- 6. Set is_deleted to 1.
- else
- 7. Initialize cur_nodep to headp and traverse list as long as the node cur_nodep accesses is not the last in the list, and the node after it does not contain the target.
- 8. if target is found
- 9. Copy the address of the node to delete into `to_free`.
- 10. Move the `restp` pointer of the node being deleted into the `restp` component of the node accessed by `cur_nodep`.
- 11. Free `to_free`'s memory block.
- 12. Decrement list size.
- 13. Set `is_deleted` to 1.
- else
- 14. Set `is_deleted` to 0.
- 15. Return `is_deleted`.

If we trace this algorithm on a few lists, we find that this algorithm is actually a generic "delete from linked list" algorithm that does not take advantage of the fact that our list is ordered. Since the list is ordered, we actually do not always need to search all the way to the end of the list to know that our target is not present. As soon as we encounter a key greater than the target, we can give up. To do this, we need only to modify the last phase of step 7 to read "and the node after it does not contain the target or a key greater than the target." In addition, we must add a test that allows us to handle a deletion request for an empty list. Figure 13.35 shows an implementation of this algorithm.

## FIGURE 13.35 Iterative Function delete

```c
/*
 * Deletes first node containing the target key from an ordered list.
 * Returns 1 if target found and deleted, 0 otherwise.
 */
int
delete(ordered_list_t *listp,    /* input/output - ordered list */
       int     target)    /* input - key of node to delete */
{
    list_node_t *to_free,    /* pointer to node to delete    */
                *cur_nodep;    /* pointer used to traverse list until it    */
    int     is_deleted;    /* points to node preceding node to delete    */

    /* If list is empty, deletion is impossible    */
    if (listp->size == 0) {
        is_deleted = 0;
```

## FIGURE 13.35 (continued)

```c
/* If target is in first node, delete it */
} else if (listp->headp->key == target) {
    to_free = listp->headp;
    listp->headp = to_free->restp;
    free(to_free);
    --(listp->size);
    is_deleted = 1;
/* Otherwise, look for node before target node; delete target */
} else {
    for (cur_nodep = listp->headp;
        cur_nodep->restp != NULL && cur_nodep->restp->key < target;
        cur_nodep = cur_nodep->restp) {
    if (cur_nodep->restp != NULL && cur_nodep->restp->key == target) {
        to_free = cur_nodep->restp;
        cur_nodep->restp = to_free->restp;
        free(to_free);
        --(listp->size);
        is_deleted = 1;
    } else
        is_deleted = 0;
    }
}
return (is_deleted);
}
```

By the time we handle all the special cases, our simple little search loop has become a fairly complex algorithm. Let's investigate to what extent writing a recursive delete_ordered_node helper function would simplify the process. Our insert_in_order helper function was quite straightforward, but then we did not have to deal with the possibility that the insertion might fail. We will pattern delete_ordered_node after insert_in_order with respect to its returning as its value a pointer to the first node of the revised list. We will also need an output parameter that is a flag indicating whether the deletion has occurred. Assuming the existence of our helper function makes delete's algorithm very simple, as shown in Fig. 13.36. We can use the algorithm we developed for our iterative delete as a guide in identifying the cases to handle in function delete_ordered_node.
