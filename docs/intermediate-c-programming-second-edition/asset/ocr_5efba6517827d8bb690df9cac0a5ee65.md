![](bbox=[0.16, 0.12, 0.46, 0.38])

![](bbox=[0.53, 0.06, 0.86, 0.38])

(a) for Table 27.1 (a)

(b) for Table 27.1 (b)

# FIGURE 27.2: Code trees. The process stops when all letters belong to the same tree.

+   3. Insert the newly created binary tree back and maintain the ascending order, as illustrated in Figure 27.1 (c).
+   4. Figure 27.1 (d) repeats the second step by creating a binary tree node as the parent of first two nodes.
+   5. Figure 27.1 (e) repeats the third step by inserting the newly creating back and maintaining the ascending order.
+   6. Figure 27.1 (f) repeats the second step again by creating a binary tree node as the parent of the first two nodes. This newly created tree node is inserted while maintaining the ascending order.

The final result is a tree shown in Figure 27.2 (a). The letters are stored in the leaf nodes. Starting from the tree's root, moving left adds 0 to the code and moving right adds 1 to the code. The code for e is 10 because, from the root, the path moves right first (adding 1) and then moves left (adding 0). The code for g is 001 because the path from the root moves left twice (adding 00) and then moves right once (adding 1). Please verify the codes in the tree are the same codes in Table 27.1 (a). This tree has the following properties, matching the rules on page 356. The tree's leaf nodes store the eight letters. Only the leaf nodes store the letters. If a node is not a leaf node, it doesn't

![](bbox=[0.48, 0.63, 0.88, 0.82])

# FIGURE 27.3: Tree nodes (solid lines) are connected by list nodes (dash lines).