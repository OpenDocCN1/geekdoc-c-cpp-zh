# Remarks on Singly-Linked Lists

# advantages:

+   - can insert element after (but not before) particular position in O(1) time
+   - can remove element at start of list in O(1) time
+   - no capacity exceeded problem like with array
+   - reduced memory cost relative to doubly-linked list as consequence of node not tracking predecessor
+   - element references are stable
+   - can find successor in list in O(1) time

# disadvantages:

+   - element data not contiguous in memory
+   - has per-element storage overhead (1 pointer for successor)
+   - cannot insert element before particular position in O(1) time
+   - cannot remove element at arbitrary position in O(1) time
+   - cannot efficiently iterate backwards over elements in list
+   - cannot find predecessor in list in O(1) time
+   - (forward) iterator requires two pointers for state (due to need for “before-begin” iterator)

typically useful when insertions and removals always performed at start of list