```
if ((head -> index) == ind) // same index, merge the nodes
{
    head -> value += val;
    if ((head -> value) == 0) // delete this node
    {
        Node * ptr = head -> next;
        free (head);
        return ptr;
    }
    return head;
}
head -> next = List_insert(head -> next, ind, val);
return head;
}
Node * List_copy(Node * arr)
{
    Node * arr2 = NULL;
    while (arr != NULL)
    {
        arr2 = List_insert(arr2, arr -> index, arr -> value);
        arr = arr -> next;
    }
    return arr2;
}
```

Below is a sample main function to test the functions.

```
// CH20:sparsemain.c
#include <stdio.h>
#include <stdlib.h>
#include "sparse.h"
int main(int argc, char ** argv)
{
    if (argc != 4)
    {
        return EXIT_FAILURE;
    }
    Node * arr1 = List_read(argv[1]);
    if (arr1 == NULL)
    {
        return EXIT_FAILURE;
    }
    Node * arr2 = List_read(argv[2]);
    if (arr2 == NULL)
    {
        List_destroy(arr1);
        return EXIT_FAILURE;
    }
    Node * arr3 = List_merge(arr1, arr2);
    int ret = List_save(argv[3], arr3);
    List_destroy(arr1);
    List_destroy(arr2);
    List_destroy(arr3);
    if (ret == 0) { return EXIT_FAILURE; }
```