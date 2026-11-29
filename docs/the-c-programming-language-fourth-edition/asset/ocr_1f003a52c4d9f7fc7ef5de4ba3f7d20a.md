The **protected** interface for implementers of derived **facets**.

ptg10564057

The constructor argument specifies whether a **locale** or a user is responsible for deleting the **facet**.

The default (0) means “let the **locale** manage” (§39.3).

All standard-library **facets** share a common structure, so the salient facts about a **facet** can be summarized by the key functions:

# **collate<C> facet** (§iso.22.4.4.1)

```
int compare(const C* b, const C* e, const C* b2, const C* e2) const;
long hash(const C* b, const C* e) const;
```

```
string_type transform(const C* b, const C* e) const;
```

To define a **facet** use **collate** as the pattern. To derive from a standard pattern, simply define the **do_** versions of the key functions providing the **facet**’s functionality. The full declarations of functions are listed (rather than use patterns) to give sufficient information to write an overriding **do_** function. For an example, see §39.4.1.1.

The **hash()** function calculates a hash value for its imput string. Obviously, this can be useful for building hash tables.

# Section 39.4.1

# **string Comparison** 1127

The **transform()** function produces a string that, when compared to another **transform()**ed string, gives the same result as comparing the strings. That is:

```
cf.compare(cf.transform(s),cf.transform(s2)) == cf.compare(s,s2)
```