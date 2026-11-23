```
```cpp
graph.insert_edge(33, 44);
graph.insert_edge(44, 55);
println!("{}", to_dot(graph, "Graph1"));

// Remove an edge and a node.
graph.erase_edge(22, 44);
graph.erase(44);
println!("{}", to_dot(graph, "Graph1"));

// Print the size of the graph.
println!("Size: {}", graph.size());
```
```

The output is as follows:

```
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
```

# # Making directed_graph a Standard Library Container

The basic directed_graph implemented in the previous sections follows the spirit, but not the letter, of the Standard Library. For most purposes, the preceding implementation is good enough. However, if you want to use the Standard Library algorithms on your directed_graph, you must do a bit more work. The C++ standard specifies member functions and type aliases that a class template must provide to qualify as a Standard Library container.

# ## Required Type Aliases

The C++ standard requires that every Standard Library container provide the following public type aliases:

| TYPE NAME | DESCRIPTION |
|---|---|
| value_type | The element type stored in the container |
| reference | A reference to the element type stored in the container |
| const_reference | A reference-to-const to the element type stored in the container |
| iterator | The type for iterating over elements of the container |