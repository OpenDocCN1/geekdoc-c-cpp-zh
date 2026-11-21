![](bbox=[0.43, 0.11, 0.57, 0.23])

Fig. 15.6 | Iterator category hierarchy.

# Container Support for Iterators

The iterator category that each container supports determines whether that container can be used with specific algorithms. Containers that support random-access iterators can be used with all Standard Library algorithms—with the exception that if an algorithm requires changes to a container’s size, the algorithm can’t be used on built-in arrays or array objects. Pointers into built-in arrays can be used in place of iterators with most algorithms. Figure 15.7 shows the iterator category of each container. The first-class containers, strings and built-in arrays are all traversable with iterators.

| Container | Iterator type | Container | Iterator type |
|---|---|---|---|
| Sequence containers (first class) | | Unordered associative containers (first class) | |
| vector | random access | unordered_set | bidirectional |
| array | random access | unordered_multiset | bidirectional |
| deque | random access | unordered_map | bidirectional |
| list | bidirectional | unordered_multimap | bidirectional |
| forward_list | forward | | |
| Ordered associative containers (first class) | | Container adapters | |
| set | bidirectional | stack | none |
| multiset | bidirectional | queue | none |
| map | bidirectional | priority_queue | none |
| multimap | bidirectional | | |

Fig. 15.7 | Iterator types supported by each container.

# Predefined Iterator typedefs

Figure 15.8 shows the predefined iterator typedefs that are found in the Standard Library container class definitions. Not every typedef is defined for every container. We use const versions of the iterators for traversing const containers or non-const containers that should not be modified. We use reverse iterators to traverse containers in the reverse direction.

> **Error-Prevention Tip 15.3**
> Operations performed on a const_iterator return references to const to prevent modification to elements of the container being manipulated. Using const_iterators where appropriate is another example of the principle of least privilege.