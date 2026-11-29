The STL provides even more generic components. By using certain adapters and function objects (or functors), you can supplement, constrain, or configure the algorithms and the interfaces for special needs. However, I’m jumping the gun. First, I want to explain the concept step-by-step by using examples. This is probably the best way to understand and become familiar with the STL.

# ## 6.2 Containers

Container classes, or containers for short, manage a collection of elements. To meet different needs, the STL provides different kinds of containers, as shown in Figure 6.2.

![](bbox=[0.04, 0.27, 0.98, 0.62])

There are three general kinds of containers:

+   1. Sequence containers are ordered collections in which every element has a certain position. This position depends on the time and place of the insertion, but it is independent of the value of the element. For example, if you put six elements into an ordered collection by appending each element at the end of the collection, these elements are in the exact order in which you put them. The STL contains five predefined sequence container classes: array, vector, deque, list, and forward_list.[^1]

+   2. Associative containers are sorted collections in which the position of an element depends on its value (or key, if it’s a key/value pair) due to a certain sorting criterion. If you put six elements into a collection, their value determines their order. The order of insertion doesn’t matter. The STL contains four predefined associative container classes: set, multiset, map, and multimap.

+   3. Unordered (associative) containers are unordered collections in which the position of an element doesn’t matter. The only important question is whether a specific element is in such a collection. Neither the order of insertion nor the value of the inserted element has an influ

[^1] Class array was added with TR1; forward_list was added with C++11.