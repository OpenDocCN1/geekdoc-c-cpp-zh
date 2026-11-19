![](bbox=[0.11, 0.06, 0.88, 0.42])

```
free (q);
return head;
}
/* not deleting the head node
Node * p = head;
q = p -> next; // p is before q
while ((q != NULL) && ((q -> value) != val))
{
    // check whether q is NULL before checking q -> value
    p = p -> next;
    q = q -> next;
}
if (q != NULL) // q -> value matches val
{
    // delete the node whose value is val
    p -> next = q -> next;
    free (q);
}
return head;
}
```

Lines 20 to 25 find the node whose value is val. The while loop stops in one of two conditions: either q is NULL or q -> value is val. To avoid a memory error, the function must check the first condition before checking the second condition. If q is NULL, then the second condition is not checked. When q is NULL, the first part of the logical AND (&&) expression is false and the entire logical AND expression is false. The program does not check whether q -> value is the same as val. This is called short-circuit evaluation and