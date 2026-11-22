![](bbox=[0.153, 0.113, 0.933, 0.483])

FIGURE 14-6: Identifying the hotspot and call stack

# LISTING 14-1: Introducing parallelism by replacing the for loop at line 7 with a cilk_for

Available for download on Wrox.com

```
1:  // This code has known data race bugs and is used as an example
2:  // to explain how to detect parallelization problems.
3:  // unsigned int stepcount;
4:  void Step()
5:  {
6:      // parallelize following loop using cilk_for in place of C for
7:      cilk_for(int i = 0; i < theTable.SortedList.Cursor; i++)
8:      {
9:          // declare and set hash table value
10:         unsigned int Hash = theTable.SortedList.List[i];
11:         if (Hash ! = 0)
12:         {
13:             // declare pointers to first & next nodes
14:             NODE *pNode = GetNode(Hash);
15:             NODE *pChain = pNode->pNext;
16:             // advance to next node and increment stepcount
17:             HashAdvance(pNode, GetNode(0));
18:             stepcount++;
19:         // while not end of list
```