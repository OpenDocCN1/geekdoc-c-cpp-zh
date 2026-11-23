```
9. }
10. return NULL;
11. }
```

```
1. treePtr findNode(treePtr root, char* value)
2. {
3. int compare;
4. if(!root)
5. return NULL;
6. compare=strcmp(root->value,value);
7. if(compare==0)
8. return root;
9. else
10. {
11. if(compare==1)
12. return findNode(root->lChild,value);
13. else
14. return findNode(root->rChild,value);
15. }
16. }
```

```
1. int frequency(treePtr root, char* value)
2. {
3. int compare;
4. if(!root)
5. return 0;
6. compare=strcmp(root->value,value);
7. if(compare==0)
8. return root->count;
9. else
10. {
11. if(compare==1)
12. return frequency(root->lChild,value);
13. else
14. return frequency(root->rChild,value);
15. }
```