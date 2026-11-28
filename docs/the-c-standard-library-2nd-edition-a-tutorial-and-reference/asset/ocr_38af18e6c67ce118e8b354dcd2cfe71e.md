```
```cpp
void forwardlist::splice_after (const_iterator pos,
forwardlist& source, const_iterator sourcePos)
```
```

```
```cpp
void forwardlist::splice_after (const_iterator pos,
forwardlist& source, const_iterator sourcePos)
```
```

+   - Move the element right after the position `sourcePos` of the list source into `*this` and insert it at the position right after iterator `pos`.
+   - `source` and `*this` may be identical. In this case, the element is moved inside the list.
+   - If `source` is a different list, it contains one element less after the operation.
+   - The caller must ensure that `pos` is a valid position of `*this`, that `sourcePos` is a valid iterator of `source`, and that `sourcePos` is not `end()`; otherwise, the behavior is undefined.
+   - Pointers, iterators, and references to members of `source` remain valid. Thus, they belong to this forward.
+   - This function does not throw.
+   - Passing `end()` or `cend()` of a container as `pos` results in undefined behavior.
+   - Provided by forward list.

```
```cpp
void forwardlist::splice_after (const_iterator pos, forwardlist& source,
const_iterator sourceBeg,
const_iterator sourceEnd)
```
```

```
```cpp
void forwardlist::splice_after (const_iterator pos, forwardlist& source,
const_iterator sourceBeg,
const_iterator sourceEnd)
```
```

+   - Move the elements of the range (`sourceBeg`, `sourceEnd`) of the list `source` into `*this` and insert them at the position right after iterator `pos`. Note that the last two arguments are not a half-open range, because it excludes both `beg` and `end`. For example, the following call moves all elements of `coll2` into the beginning of `coll1`:
+     `coll.splice_after(coll.before_begin(), coll2, coll2.before_begin(), coll2.end());`
+   - `source` and `*this` may be identical. In this case, `pos` must not be part of the moved range, and the elements are moved inside the list.
+   - If `source` is a different list, it contains fewer elements after the operation.
+   - The caller must ensure that `pos` is a valid position of `*this` and that `sourceBeg` and `sourceEnd` define a valid range that is part of `source`; otherwise, the behavior is undefined.
+   - Pointers, iterators, and references to members of `source` remain valid. Thus, they belong to this forward.
+   - This function does not throw.
+   - Passing `end()` or `cend()` of a container as `pos` results in undefined behavior.
+   - Provided by forward list.