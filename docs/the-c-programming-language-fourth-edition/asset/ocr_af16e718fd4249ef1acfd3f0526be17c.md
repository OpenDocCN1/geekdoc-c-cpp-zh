# Chapter 32

Rather, unique() moves unique elements toward the front (head) of a sequence and returns an iterator to the end of the subsequence of unique elements. For example:

```
int main()
{
    string s="abbccde";
    auto p = unique(s.begin(),s.end());
    cout << s << ' ' << p-s.begin() << '\n';
}
```

produces

abcdecde 5

That is, p points to the second c (that is, the first of the duplicates).

Algorithms that might have removed elements (but can’t) generally come in two forms: the

“plain” version that reorders elements in a way similar to unique()) and a _copy version that produces a new sequence in a way similar to unique_copy().

To eliminate duplicates from a container, we must explicitly shrink it:

```
template<class C>
void eliminate_duplicates(C& c)
{
```