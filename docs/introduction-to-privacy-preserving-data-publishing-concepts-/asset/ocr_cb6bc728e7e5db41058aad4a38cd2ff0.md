```
Algorithm 13.2.10 Identifying Minimal Moles
1: find M1 and F1 in one scan of D;
2: while i < p and Fi is not empty do
3: generate the candidate set C_{i+1} from Fi as described above;
4: scan D to count Sup(β) and P_{breach}(β) for all β in C_{i+1};
5: for all β in C_{i+1} do
6: if Sup(β) < k or P_{breach}(β) > h then
7: add β to M_{i+1};
8: else
9: add β to F_{i+1};
10: end if
11: end for
12: end for
13: end while
```

the suppression of e. |MM(e')| will be decreased by the number of minimal moles that contain e'. To compute this number, we can store all minimal moles in M' in the following MOLE-tree. The MOLE-tree contains the root labeled “null” and a root-to-leaf path for each minimal mole in M'. Each non-root node has three fields: label - the item at this node; mole-num - the number of minimal moles that pass this node; node-link - the link pointing to the next node with the same label. In addition, the Score table contains three fields for each remaining public item e: |MM(e)|, IL(e), head-of-link(e) that points to the first node on the node-link for e. On suppressing e, all minimal moles containing e can be found and deleted by following the node-link for e. The next example illustrates this update.

# **Example 13.3**

Figure 13.1 shows the MOLE-tree for seven minimal moles

$M^* = \{db, da, dg, dc, ba, bg, bf\}$,

where items are arranged in the descending order of |MM(e)|. Assume IL(e) = Sup(e). The node < b : 3 > indicates that 3 minimal moles pass the node, i.e., ba, bg, bf. The entry < b : 4.3 > in the Score table indicates |MM(b)| = 4.IL(b) = 3. Since the item d has the maximum Score = |MM|/IL, we first suppress d by deleting all minimal moles passing the (only) node for d. This is done by traversing the subtree at the node for d and decreasing |MM| for b, a, g, and c by 1, and decreasing |MM| for d by 4. Now |MM(d)| and |MM(c)| become 0, so the entries for d and c are deleted from the Score table. The new MOLE-tree and Score table are shown in Figure 13.2. Next, the item b has the maximum |MM|/IL and is suppressed. At this point, all remaining moles are deleted and now the Score table becomes empty.