Note that you can’t specify the maximum load factor as part of the type or via a constructor argument, although this is something you might often want to set initially. To specify the maximum load factor, you have to call a member function right after construction (see Table 7.49):

```
std::unordered_set<std::string> coll; 
coll.max_load_factor(0.7);
```

The argument for `max_load_factor()` has to be a `float`. In general, a value between 0.7 and 0.8 provides a good compromise between speed and memory consumption. Note that the default maximum load factor is 1.0, which means that, usually, collisions apply before rehash happens. For this reason, if speed is an issue, you should always explicitly set the maximum load factor.

# ## Layout Operations

Unordered containers also provide operations to query and influence the internal layout. Table 7.49 lists these operations.

| Operation | Effect |
| :--- | :--- |
| c.hash_function() | Returns the hash function |
| c.key_eq() | Returns the equivalence predicate |
| c.bucket_count() | Returns the current number of buckets |
| c.max_bucket_count() | Returns the maximum number of buckets possible |
| c.load_factor() | Returns the current load factor |
| c.max_load_factor() | Returns the current maximum load factor |
| c.max_load_factor(val) | Sets the maximum load factor to val |
| c.rehash(bnum) | Rehashes the container so that it has a bucket size of at least bnum |
| c.reserve(num) | Rehashes the container so that is has space for at least num elements (since C++11) |

Besides `max_load_factor()`, the member functions `rehash()` and `reserve()` are important. They provide the functionality to rehash an unordered container (i.e., change the number of buckets) with a slightly different interface: Originally, with TR1, only `rehash()` was provided, which is a request to provide a hash table with a bucket size of at least the size passed. The problem was that with this interface, you still had to take the maximum load factor into account. If the maximum load factor is 0.7 and you want to be prepared for 100 elements, you have to divide 100 by 0.7 to compute the size that does not cause rehashing as long as no more than 100 elements have been inserted. That is, you have to pass 143 to `rehash()` to avoid further rehashing for up to 100 elements. With `reserve()`, this computing is done internally, so you can simply pass the number of elements the hash table should be prepared for:

```
coll.rehash(100);   //prepare for 100/max_load_factor() elements
coll.reserve(100);  //prepare for 100 elements (since C++11)
```