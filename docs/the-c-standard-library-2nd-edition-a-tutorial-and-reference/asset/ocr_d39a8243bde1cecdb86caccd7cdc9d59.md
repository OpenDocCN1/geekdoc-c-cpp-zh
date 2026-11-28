| Operation | Effect |
| :--- | :--- |
| c.insert(val) | Inserts a copy of val and returns the position of the new element and, for unordered containers, whether it succeeded |
| c.insert(pos, val) | Inserts a copy of val and returns the position of the new element (pos is used as a hint pointing to where the insert should start the search) |
| c.insert(beg, end) | Inserts a copy of all elements of the range [beg,end) (returns nothing) |
| c.insert(initlist) | Inserts a copy of all elements in the initializer list initlist (returns nothing; since C++11) |
| c.emplace(args...) | Inserts a copy of an element initialized with args and returns the position of the new element and, for unordered containers, whether it succeeded (since C++11) |
| c.emplace_hint(pos, args...) | Inserts a copy of an element initialized with args and returns the position of the new element (pos is used as a hint pointing to where the insert should start the search) |
| c.erase(val) | Removes all elements equal to val and returns the number of removed elements |
| c.erase(pos) | Removes the element at iterator position pos and returns the following position (returned nothing before C++11) |
| c.erase(beg, end) | Removes all elements of the range [beg,end) and returns the following position (returned nothing before C++11) |
| c.clear() | Removes all elements (empties the container) |

# Table 7.54. Insert and Remove Operations of Unordered Containers

+   * **Unordered sets** provide the following interface:
+       ```cpp
+       pair<iterator, bool> insert(const value_type& val);
+       iterator insert(iterator posHint,
+                       const value_type& val);
+       template <typename... Args>
+       pair<iterator, bool> emplace(Args&&... args);
+       template <typename... Args>
+       iterator emplace_hint(const_iterator posHint,
+                             Args&&... args);
+       ```

+   * **Unordered multisets** provide the following interface:
+       ```cpp
+       iterator insert(const value_type& val);
+       iterator insert(iterator posHint,
+                       const value_type& val);
+       template <typename... Args>
+       iterator emplace(Args&&... args);
+       ```