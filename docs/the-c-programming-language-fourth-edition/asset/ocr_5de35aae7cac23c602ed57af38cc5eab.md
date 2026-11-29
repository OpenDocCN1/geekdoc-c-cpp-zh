equal(b,e,b2,f)
Is f(v,v2) for all corresponding elements of
[b:e) and [b2:b2+(e-b))?

pair(p1,p2)=mismatch(b,e ,b2)
p1 points to the first element in [b:e) and
p2 points to the first element in [b2:b2+(e-b))
such that !(*p1==*p2) or p1==e

pair(p1,p2)=mismatch(b,e ,b2,f)
p1 points to the first element in [b:e) and
p2 points to the first element in [b2:b2+(e-b))
such that !f(*p1, *p2) or p1==e

The mismatch() looks for the first pair of elements of two sequences that compare unequal and returns iterators to those elements. No end is specified for the second sequence; that is, there is no last2. Instead, it is assumed that there are at least as many elements in the second sequence as in
ptg10564057

the first, and first2+(last–first) is used as last2. This technique is used throughout the standard library, where pairs of sequences are used for operations on pairs of elements. We could implement mismatch() like this:

```
template<class In, class In2, class Pred = equal_to<Value_type<In>>>>
pair<In, In2> mismatch(In first, In last, In2 first2, Pred p ={})
{
```

```
while (first != last && p(*first, *first2)) {
```