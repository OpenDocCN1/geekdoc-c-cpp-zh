```
Remove(11)
Count: 9
Contains(11): False
Contains(-12): True
IndexOf(5): 3
tree[3]: 5
```

Note that:

+   a. The console shows the output of the TestIntegerTree method.
+   b. The tree is displayed in numerical order by the WalkTree method.
+   c. Initially, the list contains 10 items, and then after the Remove method is called, the tree contains nine items.
+   d. The Remove method removes the value 11, so the result of the Contains method is false. Note also that the Contains method verifies the presence of the value – 12.
+   e. The IndexOf method reports that the value 5 is in position 3 in the list. This is confirmed by retrieving the value in position 3, which is shown to be 5.

10. Press ENTER, and then verify that the output in the console window resembles the following code example.

```
TestDeleteRootNodeInteger()
Before
-12
-8
0
5
5
10
10
11
14
15
Remove 10 twice
After
-12
```