# Chapter 8
STL Container Members in Detail

This chapter discusses in detail all the operations that STL containers provide. The types and members are grouped by functionality. For each type and operation, this chapter describes the signature, the behavior, and the container types that provide it. Possible containers types are array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, and string. In the following sections, container means the container type that provides the member.

# 8.1 Type Definitions

+   container::value_type
+   - The type of elements.
+   - For (unordered) sets and multisets, it is constant.
+   - For (unordered) maps and multimaps, it is pair <const key-type, mapped-type>.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

+   container::reference
+   - The type of element references.
+   - Typically container::value_type&.
+   - For vector<bool>, it is an auxiliary class (see Section 7.3.6, page 282).
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.

+   container::const_reference
+   - The type of read-only element references.
+   - Typically const container::value_type&.
+   - For vector<bool>, it is bool.
+   - Provided by array, vector, deque, list, forward list, set, multiset, map, multimap, unordered set, unordered multiset, unordered map, unordered multimap, string.