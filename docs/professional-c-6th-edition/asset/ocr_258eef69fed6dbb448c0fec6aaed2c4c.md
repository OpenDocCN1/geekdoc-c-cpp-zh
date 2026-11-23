```
// Search a node using the find() Standard Library algorithm.
auto result { find(begin(graph), end(graph), 22) };
if (result == end(graph)) { print("Node 22 found."); }
else { print("Node 22 NOT found."); }
```

```
// Count all nodes with values > 22.
auto count { count_if(begin(graph), end(graph),
[](const auto& node) { return node > 22; }) };
print("nodes > 22.", count);
```

```
// Use the iterator-based erase() member function in combination with find().
graph.erase(find(begin(graph), end(graph), 44));
```

This code snippet also shows that, thanks to the support for iterators, Standard Library algorithms can be used with a directed_graph. However, since directed_graph supports only const iterators, only non-modifying Standard Library algorithms are supported, just as with std::set. For example, the following code snippet using the remove-erase idiom does not compile:

```
graph.erase(remove_if(begin(graph), end(graph),
[](const auto& node) { return node > 22; }), end(graph));
```

# Adding Support for Reverse Iterators

If your container supplies bidirectional iterators, it is considered reversible. Reversible containers should have two additional type aliases:

| TYPE NAME | DESCRIPTION |
|---|---|
| reverse_iterator | The type for iterating over elements of the container in reverse order |
| const_reverse_iterator | A version of reverse_iterator for iterating over const elements of the container in reverse order |

Additionally, the container should provide rbegin() and rend(), which are symmetric with begin() and end(); and it should provide crbegin() and crend(), which are symmetric with cbegin() and cend().

The directed_graph iterators are bidirectional, which means they should support reverse iteration. The following code snippet highlights the necessary changes. The two new type aliases use std::reverse_iterator adapter provided by the Standard Library and described in Chapter 17 to convert the directed_graph iterators to behave as reverse iterators.

```
export template <typename T>
class directed_graph
{
public:
    // Other type aliases omitted for brevity.
    using reverse_iterator = std::reverse_iterator<iterator>;
    using const_reverse_iterator = std::reverse_iterator<const_iterator>;

    // Reverse iterator member functions.
    reverse_iterator rbegin() noexcept;
    reverse_iterator rend() noexcept;
```