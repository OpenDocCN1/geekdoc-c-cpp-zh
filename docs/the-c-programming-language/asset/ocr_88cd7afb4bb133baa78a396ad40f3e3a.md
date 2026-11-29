# ### 33.2.2 Insert Iterators

Producing output through an iterator into a container implies that elements following the one pointed to by the iterator can be overwritten. This implies the possibility of overflow and consequent memory corruption. For example:

```
```cpp
void f(vector<int>& vi)
{
    fill_n(vi.begin(),200,7);      // assign 7 to vi[0]..[199]
}
```
```

If `vi` has fewer than 200 elements, we are in trouble.

In `<iterator>`, the standard library provides a solution in the form of an `inserter`; when written to, an inserter inserts a new element into a sequence rather than overwriting an existing element. For example:

```
```cpp
void g(vector<int>& vi)
{
    fill_n(back_inserter(vi),200,7);      // add 200 7s to the end of vi
}
```
```

When writing to an element through an insert iterator, the iterator inserts its value rather than over-writing the element pointed to. So, a container grows by one element each time a value is written to it through an insert iterator. Inserters are as simple and efficient as they are useful.

There are three insert iterators:

+   - `insert_iterator` inserts before the element pointed to using `insert()`.
+   - `front_insert_iterator` inserts before the first element of a sequence using `push_front()`.
+   - `back_insert_iterator` inserts after the last element of the sequence using `push_back()`.

An inserter is usually constructed by a call to a helper function:

| Inserter Construction Functions (§iso.24.5.2) | |
|---|---|
| `ii=inserter(c,p)` | `ii` is an `insert_iterator` pointing to `p` in container `c` |
| `ii=back_inserter(c)` | `ii` is a `back_insert_iterator` pointing to `back()` in container `c` |
| `ii=front_inserter(c)` | `ii` is a `front_insert_iterator` pointing to `front()` in container `c` |

The iterator passed to `inserter()` must be an iterator into the container. For a sequence container, that implies that it must be a bidirectional iterator (so that you can insert before it). For example, you can’t use `inserter()` to make an iterator to insert into a `forward_list`. For an associative container, where that iterator is only used as a hint for where to insert, a forward iterator (e.g., as provided by an `unordered_set`) can be acceptable.

An inserter is an output iterator:

| `insert_iterator<C>` Operations (§iso.24.5.2) (continues) | |
|---|---|
| `insert_iterator p(c,q);` | Insert for container `c` pointing to `*q`; `q` must point into `c` |
| `insert_iterator p(q);` | Copy constructor: `p` is a copy of `q` |
| `p=q` | Copy assignment: `p` is a copy of `q` |
| `p=move(q)` | Move assignment: `p` points to what `q` pointed to |