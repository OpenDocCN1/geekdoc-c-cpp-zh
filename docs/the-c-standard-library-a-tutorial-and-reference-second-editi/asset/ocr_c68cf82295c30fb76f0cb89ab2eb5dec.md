The normal application of the asso_inserter demonstrates the copy() call:

```
std::copy (vals.begin(), vals.end(), // source
        asso_inserter(coll)); // destination
```

Here, asso_inserter(coll) creates an inserter that inserts any argument passed into coll, calling
coll.insert(val).

The other statements demonstrate the behavior of the inserter in detail. The output of the program
is as follows:

```
1 2 3
55 44 1 2 3
-4 33 55 44 67 1 13 2 3 5
```

Note that this iterator could also be used by associative containers. Thus, if you replace
unordered_set by set in both the include directive and the declaration of coll, the program
would still work (although the elements in the container would be sorted then).