+   - scapegoat tree is self-balancing binary search tree
+   - provides worst-case O(log n) search time
+   - provides insertion and removal in amortized O(log n) time
+   - unlike other self-balancing binary search trees that provide worst-case O(log n) search time, scapegoat trees have *no additional per-node overhead* compared to regular binary search tree
+   - rebalancing can potentially be very expensive, although only infrequently
+   - consequently, insertion and removal operations have worst-case O(n) time
+   - example realizations of scapegoat trees:
+     - boost::intrusive::sgtree, boost::intrusive::sg_set, and boost::intrusive::sg_multiset