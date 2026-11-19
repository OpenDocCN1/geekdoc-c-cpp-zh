```
printCodeBook(cbook, pfptr);
// step 5:
encodeFile(infile, outfile, cbook, tree);
Tree_destroy(tree);
destroyCodeBook(cbook);
return total;
}
```

The countOccur function has already been explained in Section 27.2.1. The next sections explains the buildCodeTree, buildCodeBook, and encodeFile functions.

# 27.4.4.2 buildCodeTree Function

The buildCodeTree function closely reflects the procedure described in Figure 27.1.

```
TreeNode * buildCodeTree(CharOccur * chararr, int length, FILE * pfptr)
{
ListNode * head = NULL;
int ind;
// build the list with ascending order
for (ind = 0; ind < length; ind ++)
{
CharOccur * optr = & chararr[ind];
if ((optr -> occur) != 0)
{
head = List_insertChar(head, optr -> ascii, optr -> occur);
}
}
List_print(head, pfptr);
// merge the nodes and build the tree
while ((head -> next) != NULL)
{
TreeNode * tree1 = head ->> tnptr;
TreeNode * tree2 = (head -> next) -> tnptr;
TreeNode * tp = Tree_merge(tree1, tree2);
ListNode * p = head;
ListNode * q = head -> next;
head = List_insertTree(q -> next, tp, true);
free (p);
free (q);
}
List_print(head, pfptr);
TreeNode * tree = head -> tnptr;
free (head); // list no longer needed
return tree;
}
```

# 27.4.4.3 List_insertTree Function

The List_insertTree function is used for both compression and decompression. For compression, the list nodes should keep the ascending order of the occurrences. For