This tree still meets the criteria that the key of every node is greater than that of its left sub-node and less than that of its right sub-node:

```
left->first<first && first<right->first
```

However, this version of the tree is unbalanced, so we now have three "hops" to reach Apple and Kiwi, rather than the two we had in the balanced tree. For trees of many nodes the difference can be very significant, so the trees used to implement maps are balanced.

We don't have to understand about trees to use map. It is just reasonable to assume that professionals understand at least the fundamentals of their tools. What we do have to understand is the interface to map provided by the standard library. Here is a slightly simplified version:

```
template<class Key, class Value, class Cmp = less<Key> > class map {
  // ...
  typedef pair<Key,Value> value_type; // a map deals in (Key,Value) pairs
  typedef sometype1 iterator; // probably a pointer to a tree node
  typedef sometype2 const_iterator;
  iterator begin(); // points to first element
  iterator end(); // points one beyond the last element
  Value& operator[](const Key& k); // subscript with k
  iterator find(const Key& k); // is there an entry for k?
  void erase(iterator p); // remove element pointed to by p
  pair<iterator, bool> insert(const value_type&); // insert a (key,value) pair
  // ...
};
```

You can find the real version in <map>. You can imagine the iterator to be a Node*, but you cannot rely on your implementation using that specific type to implement iterator.

The similarity to the interfaces for vector and list (§20.5 and §B.4) is obvious. The main difference is that when you iterate, the elements are pairs – of type pair<Key,Value>. That type is another useful STL type:

```
template<class T1, class T2> struct pair {
  typedef T1 first_type;
  typedef T2 second_type;
```