they can – and in realistic scenarios typically do – cause rehashing of all elements. These functions are used to ensure that rehashing takes place at relatively convenient times in a program’s execution. For example:

```
unordered_set<Record,][(const Record& r) { return hash(r.name); }>
people;
// ...
contexpr int expected = 1000000;
// expected maximum number of elements
people.max_load_factor(0.7);
// at most 70% full
people.reserve(expected); // about 1,430,000 buckets
```

# 920 STL Containers

# Chapter 31

You need to experiment to find a suitable load factor for a given set of elements and a particular hash function, but 70% (0.7) is often a good choice.

# Bucket Interface (§iso.23.2.5)

n=c.bucket_count() n is the number of buckets in c (the size of the hash table); noexcept

n=c.max_bucket_count() n is the largest possible number of elements in a bucket; noexcept

m=c.bucket_size(e(n)

m is the number of elements in the nth bucket