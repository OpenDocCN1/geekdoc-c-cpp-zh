# Maps and Sets

> Write programs that do one thing and do it well. Write programs to work together. – Doug McIlroy

The C++ standard library offers more containers than vector and list. In this chapter, we introduce the associative containers map and unordered_map in which we can look up a value by giving a "key." For example, looking for a record by quoting a name. Such types are pervasive in applications because they simplify and speed up common tasks. Some types are not standard-library containers, but can be seen as a sequence of elements. Examples are built-in arrays and I/O streams. The notion of iterators is so flexible that such types can be fitted into the framework. To benefit from that flexibility, we generalize ranges.

+   - §20.1 Associative containers
+   - §20.2 map Structured binding; map overview; Another map example
+   - §20.3 unordered_map
+   - §20.4 Timing Dates
+   - §20.5 set
+   - §20.6 Container overview Almost containers; array; Adapting built-in arrays to the STL; Adapting I/O streams to the STL; Using a set to keep order
+   - §20.7 Ranges and iterators Iterator categories; Output ranges