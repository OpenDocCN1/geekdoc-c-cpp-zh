```
O - 0
O O - 1
O - 1
O O - 2
O - 2
O O - 2
O - 1
OO - 3
OO - 3
OO - 4
OO - 3
OOOO - 5
OO - 5
OO - 5
OO - 6
OOOO - 7
0000 - 8
00000 - 9
O - 5
O - 3
O - 2
O - 0
O - 1
OO - 4
OO - 9
OO - 7
OO - 8
OO - 6
0000 - new Input and all Classes exhausted
00000 - new Input and all Classes exhausted
```

The above illustrates the new patterns that are being added to groups. The pattern is shown on the left and the group number on the right. Some patterns are repeated, others are close enough that a group number is repeated. Finally, once all of the groups are used, no new patterns can be learned.

This is very similar to a self-organizing map, in that patterns are learned with no actual supervision given. The network is told what the patterns are, but are left to group them itself.

However, there are some important differences between a SOM and an ART network. The ART network has no distinct training phase. It exhibits plasticity. It is shaped and modeled as it is used. The network began