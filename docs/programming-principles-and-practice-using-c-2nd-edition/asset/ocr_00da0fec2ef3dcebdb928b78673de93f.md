We can illustrate lookup in an (unsorted) vector, a balanced binary tree, and a hash table graphically like this:

+   Lookup in unsorted vector:

![](bbox=[0.156, 0.162, 0.441, 0.19])

+   Lookup in map (balanced binary tree):

![](bbox=[0.156, 0.25, 0.41, 0.38])

+   Lookup in unordered_map (hash table):

![](bbox=[0.16, 0.47, 0.61, 0.58])

The STL unordered_map is implemented using a hash table, just as the STL map is implemented using a balanced binary tree, and an STL vector is implemented using an array. Part of the utility of the STL is to fit all of these ways of storing and accessing data into a common framework together for algorithms. The rule of thumb is:

+   Use vector unless you have a good reason not to.

+   Use map if you need to look up based on a value (and if your key type has a reasonable and efficient less-than operation).

+   Use unordered_map if you need to do a lot of lookup in a large map and you don't need an ordered traversal (and if you can find a good hash function for your key type).

Here, we will not describe unordered_map in any detail. You can use an unordered_map with a key of type string or int exactly like a map, except that