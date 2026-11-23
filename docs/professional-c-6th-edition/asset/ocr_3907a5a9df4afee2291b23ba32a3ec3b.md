# stack Operations

Just as for queue, C++23 adds a constructor accepting an iterator pair, [begin, end), which constructs a stack containing the elements from the given iterator range. Also like queue, stack provides push(), emplace(), pop(), and push_range() (C++23). The difference is that push() and push_range() add new elements to the top of the stack, “pushing down” all elements inserted earlier, and pop() removes the element from the top of the stack, which is the most recently inserted element. The top() member function returns a reference-to-const to the top element if called on a const object, and a reference-to-non-const if called on a non-const object.

> WARNING pop() does not return the element popped. If you want to retain a copy, you must first retrieve it with top().

The stack supports empty(), size(), swap(), and the standard comparison operators.

# stack Example: Revised Error Correlator

You can rewrite the previous ErrorCorrelator class so that it gives out the most recent error instead of the one with the highest priority. The only change required is to change m_errors from a priority_queue to a stack. With this change, the errors are distributed in LIFO order instead of priority order. Nothing in the member function definitions need to change because the push(), pop(), top(), and empty() member functions exist on both a priority_queue and a stack.

# ASSOCIATIVE CONTAINERS

The C++ Standard Library provides several different types of associative containers:

+   Ordered associative containers: map, multimap, set, and multiset.

+   Unordered associative containers: unordered_map, unordered_multimap, unordered_set, and unordered_multiset. These are also known as hash tables.

+   Flat associative container adapters: flat_map, flat_multimap, flat_set, and flat_multiset. These adapt sequential containers to behave as ordered associative containers.

# Ordered Associative Containers

Unlike the sequential containers, the ordered associative containers do not store elements in a linear configuration. Instead, they provide a mapping of keys to values. They generally offer insertion, deletion, and lookup times that are equivalent to each other.

There are four ordered associative containers provided by the Standard Library: map, multimap, set, and multiset. Each of these containers stores its elements in a sorted, tree-like data structure.