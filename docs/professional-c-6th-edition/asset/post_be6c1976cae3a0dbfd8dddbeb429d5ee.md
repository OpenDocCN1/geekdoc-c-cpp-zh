
## Removing All Elements

clear() simply clears the entire graph:

```cpp
template <typename T>
void directed_graph<T>::clear() noexcept
{
    m_nodes.clear();
}
```

## Swapping Graphs

Since directed_graph has only one data member, a vector container, swapping two directed_graphs just means swapping their single data member:

```cpp
template <typename T>
void directed_graph<T>::swap(directed_graph& other_graph) noexcept
{
    m_nodes.swap(other_graph.m_nodes);
}
```

The following stand-alone exported swap() function is also provided, which simply forwards to the public swap() member function:

```cpp
export template <typename T>
void swap(directed_graph<T>& first, directed_graph<T>& second) noexcept
{
    first.swap(second);
}
```

## Accessing Nodes

The public interface of directed_graph supports accessing nodes based on their index with operator[]. Its implementation is straightforward. Just as with vector, the operator does not perform any bounds checking on the requested index:

```cpp
template <typename T>
const T& directed_graph<T>::operator[](std::size_t index) const
{
    return m_nodes[index].value();
}
```

## Comparing Graphs

Two directed_graphs are equal if and only if they contain the same set of nodes and the same set of edges between all the nodes. A slight complication arises from the fact that the two directed_graphs could have been created by adding nodes to them in different order, as such, the implementation cannot just compare the m_nodes data member but instead needs to do a bit more work.

The code first checks the size of both directed_graphs. If the size is different, both graphs cannot be the same. If they have the same size, the code iterates over all the nodes of one of the graphs. For each node, it tries to find same node in the other graph. If it doesn't find such a node, the graphs are not equal. If it does find such a node, the adjacent node indices are converted to adjacent node values using a get_adjacent_nodes_values() helper member function, and those values are then compared for equality.

```cpp
template <typename T>
bool directed_graph<T>::operator==(const directed_graph& rhs) const
{
    if (m_nodes.size() != rhs.m_nodes.size()) { return false; }

    for (auto& node : m_nodes) {
        const auto rhsNodeIter = rhs.find_node(node.value());
        if (rhsNodeIter == std::end(rhs.m_nodes)) { return false; }

        const auto adjacent_values_lhs = get_adjacent_nodes_values(
            node.get_adjacent_nodes_indices());
        const auto adjacent_values_rhs = rhs.get_adjacent_nodes_values(
            rhsNodeIter->get_adjacent_nodes_indices());
        if (adjacent_values_lhs != adjacent_values_rhs) { return false; }
    }
    return true;
}
```

```cpp
template <typename T>
std::set<T> directed_graph<T>::get_adjacent_nodes_values(
    const typename details::graph_node<T>::adjacency_list_type& indices) const
{
    std::set<T> values;
    for (auto& index : indices) { values.insert(m_nodes[index].value()); }
    return values;
}
```

## Getting Adjacent Nodes

The public interface provides a get_adjacent_nodes_values() member function accepting a node_value of type reference-to-const T as parameter. It returns a set containing the values of the nodes adjacent to the given node. If the given node does not exist, an empty set is returned. The implementation uses the get_adjacent_nodes_values() overload accepting a list of indices as implemented in the previous section:

```cpp
template <typename T>
std::set<T> directed_graph<T>::get_adjacent_nodes_values(const T& node_value) const
{
    auto iter { find_node(node_value) };
    if (iter == std::end(m_nodes)) { return {}; }
    return get_adjacent_nodes_values(iter->get_adjacent_nodes_indices());
}
```

## Querying the Graph Size

Finally, the size() member function returns the number of nodes in the graph:

```cpp
template <typename T>
std::size_t directed_graph<T>::size() const noexcept
{
    return m_nodes.size();
}
```

## Printing Graphs

Graphs can be printed in a standard format called DOT, a graph description language. There are tools available that understand DOT-formatted graphs and that can convert them into graphical representations. To make it easier to test the directed_graph code, the following to_dot() conversion function can be used. An example of its use is given in the next section.

```cpp
// Returns a given graph in DOT format.
export template <typename T>
std::string to_dot(const directed_graph<T>& graph, std::string_view graph_name)
{
    std::ostringstream output;
    std::println(output, "digraph {} {{", graph_name);
    for (std::size_t index { 0 }; index < graph.size(); ++index) {
        const auto& node_value { graph[index] };
        const auto adjacent_values { graph.get_adjacent_nodes_values(node_value) };
        if (adjacent_values.empty()) {
            std::println(output, "{}", node_value);
        } else {
            for (auto& neighbor : adjacent_values) {
                std::println(output, "{} -> {}", node_value, neighbor);
            }
        }
    }
    std::println(output, "}}");
    return std::move(output).str();
}
```

## Using the Basic Directed Graph

We have now completed the full implementation of a basic directed graph class. It's high time to give this class a test drive. Here is a small program demonstrating the basic directed_graph class template:

```cpp
// directed_graph<int> graph;
// Insert some nodes and edges.
graph.insert(11);
graph.insert(22);
graph.insert(33);
graph.insert(44);
graph.insert(55);
graph.insert_edge(11, 33);
graph.insert_edge(22, 33);
graph.insert_edge(22, 44);
graph.insert_edge(22, 55);
```

```cpp
graph.insert_edge(33, 44);
graph.insert_edge(44, 55);
std::println("{}", to_dot(graph, "Graph1"));

// Remove an edge and a node.
graph.erase_edge(22, 44);
graph.erase(44);
std::println("{}", to_dot(graph, "Graph1"));

// Print the size of the graph.
std::println("Size: {}", graph.size());
```

The output is as follows:

```
digraph Graph1 {
  11 -> 33
  22 -> 33
  22 -> 44
  22 -> 55
  33 -> 44
  44 -> 55
  55
}
digraph Graph1 {
  11 -> 33
  22 -> 33
  22 -> 55
  33
  55
}
Size: 4
```

## Making directed_graph a Standard Library Container

The basic directed_graph implemented in the previous sections follows the spirit, but not the letter, of the Standard Library. For most purposes, the preceding implementation is good enough. However, if you want to use the Standard Library algorithms on your directed_graph, you must do a bit more work. The C++ standard specifies member functions and type aliases that a class template must provide to qualify as a Standard Library container.

### Required Type Aliases

The C++ standard requires that every Standard Library container provide the following public type aliases:

| TYPE NAME | DESCRIPTION |
|---|---|
| value_type | The element type stored in the container |
| reference | A reference to the element type stored in the container |
| const_reference | A reference-to-const to the element type stored in the container |
| iterator | The type for iterating over elements of the container |
| const_iterator | A version of iterator for iterating over const elements of the container |
| size_type | A type that can represent the number of elements in the container; this is usually just size_t (from <cstddef>) |
| difference_type | A type that can represent the difference of two iterators for the container; this is usually just ptrdiff_t (from <cstddef>) |

Here are the definitions for the directed_graph class template of all these type aliases except iterator and const_iterator. Writing iterators is covered in detail later in this chapter.

```cpp
export template <typename T>
class directed_graph
{
public:
    using value_type = T;
    using reference = value_type&;
    using const_reference = const value_type&;
    using size_type = std::size_t;
    using difference_type = std::ptrdiff_t;
};
// Remainder of class definition omitted for brevity.
```

With these type aliases, some member functions can be slightly modified. For example, here is the earlier definition for operator[]:

```cpp
const T& operator[] (std::size_t index) const;
```

With the new type aliases, this can be written as follows:

```cpp
const_reference operator[] (size_type index) const;
```

## Required Member Functions

In addition to the obligatory type aliases, every container must provide the following member functions:

| MEMBER FUNCTION | DESCRIPTION | WORST-CASE COMPLEXITY |
|---|---|---|
| Default constructor | Constructs an empty container | Constant |
| Copy constructor | Performs a deep copy of the container | Linear |
| Move constructor | Performs a move constructing operation | Constant |
| Copy assignment operator | Performs a deep copy of the container | Linear |
| Move assignment operator | Performs a move assignment operation | Constant |
