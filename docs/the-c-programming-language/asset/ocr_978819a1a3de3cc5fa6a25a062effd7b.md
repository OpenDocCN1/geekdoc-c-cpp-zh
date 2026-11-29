Rather, `unique()` moves unique elements toward the front (head) of a sequence and returns an iterator to the end of the subsequence of unique elements. For example:

```
```cpp
int main()
{
    string s ="abbcccdde";

    auto p = unique(s.begin(),s.end());
    cout << s << ' ' << p-s.begin() << '\n';
}
```
```

produces

```
```text
abbcccdde 5
```
```

That is, `p` points to the second `e` (that is, the first of the duplicates).

Algorithms that might have removed elements (but can't) generally come in two forms: the “plain” version that reorders elements in a way similar to `unique()` and a `_copy` version that produces a new sequence in a way similar to `unique_copy()`.

To eliminate duplicates from a container, we must explicitly shrink it:

```
```cpp
template<class C>
void eliminate_duplicates(C& c)
{
    sort(c.begin(),c.end());            // sort
    auto p = unique(c.begin(),c.end()); // compact
    c.erase(p,c.end());                 // shrink
}
```
```

I could equivalently have written `c.erase(unique(c.begin(),c.end()),c.end())`, but I don’t think such terseness improves readability or maintainability.

# ### 32.5.3 remove() and replace()

The `remove()` algorithm “removes” elements to the end of a sequence:

| `remove (§iso.25.3.8)` | |
|---|---|
| `p=remove(b,e,v)` | Remove elements with value `v` from `[b:e)`, such that `[b:p)` becomes the elements for which `!(q==v)` |
| `p=remove_if(b,e,v,f)` | Remove elements `q` from `[b:e)`, such that `[b:p)` becomes the elements for which `!f(q)` |
| `p=remove_copy(b,e,out,v)` | Copy elements from `[b:e)` for which `!(q==v)` to `[out:p)` |
| `p=remove_copy_if(b,e,out,f)` | Copy elements from `[b:e)` for which `!f(q)` to `[out:p)` |
| `reverse(b,e)` | Reverse the order of elements in `[b:e)` |
| `p=reverse_copy(b,e,out)` | Copy `[b:e)` into `[out:p)` in reverse order |

The `replace()` algorithm assigns new values to selected elements: