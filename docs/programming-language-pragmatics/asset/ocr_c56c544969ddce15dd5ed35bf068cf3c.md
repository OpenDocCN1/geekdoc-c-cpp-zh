```
template<typename V>
class list {
    list_node<V> header;
public:
    list_node<V>* head() { ... }
    void append(list_node<V>* new_node) { ...
    ...
};
```

```
template<typename V>
class queue : private list<V> {
public:
    using list<V>::empty;
    void enqueue(const V v) { ...
    V dequeue() { ...
    V head() { ...
};
```

```
typedef list_node<int> int_list_node;
typedef list_node<string> string_list_node;
typedef list<int> int_list;
...
```

# DESIGN & IMPLEMENTATION

# 10.2 Containers/collections

In object-oriented programming, an abstraction that holds a collection of objects of some given class is often called a _container_. Common containers include sorted and unsorted sets, stacks, queues, and dictionaries, implemented as lists, trees, hash tables, and various other concrete data structures. All of the major object-oriented languages include extensive container libraries. A few of the issues involved in their creation have been hinted at in this section. Which classes are derived from which others? When do we say that “X is a Y” instead of “X contains/uses a Y”? Which operations are supported, and what is their time complexity? How much “memory churn” (heap allocation and garbage collection) does each operation incur? Is everything type safe? How extensive is the use of generics? How easy is it to iterate over the contents of a container? Given these many questions, the design of safe, efficient, and flexible container libraries is a complex and difficult art. For an approach that builds on the gp_list_node base class of Example 10.14, but still leverages templates to avoid the need for type casts, see Exercise 10.8.