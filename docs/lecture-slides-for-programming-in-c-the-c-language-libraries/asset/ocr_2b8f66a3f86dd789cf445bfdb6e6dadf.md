# examples of realizations of container ADTs:

+   - std::array, std::vector, std::list, std::forward_list
+   - std::set, std::multiset, std::map, std::multimap
+   - std::unordered_set, std::unordered_multiset,
+   - std::unordered_map, std::unordered_multimap
+   - boost::intrusive::slist, boost::intrusive::list

# container ADTs can differ in many ways:

+   - number of elements container can store (e.g., one versus multiple)
+   - whether values stored by container must be unique
+   - associative versus non-associative
+   - ordered versus unordered
+   - homogeneous versus heterogeneous
+   - intrusive versus nonintrusive
+   - concurrency properties (e.g., not thread safe, thread safe, lock free)