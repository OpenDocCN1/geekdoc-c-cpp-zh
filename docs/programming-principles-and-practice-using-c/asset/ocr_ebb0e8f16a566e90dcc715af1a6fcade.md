One advantage of set over map is that you can use the value obtained from an iterator directly. Since there is no (key,value) pair as for map (§21.6.3), the dereference operator gives a value of the element type:

```
typedef set<Fruit>::const_iterator SI;
for (SI p = inventory.begin(); p!=inventory.end(); ++p) cout << *p << '\n';
```

Assuming, of course, that you have defined << for Fruit.

# 21.7 Copying

In §21.2, we deemed find() “the simplest useful algorithm.” Naturally, that point can be argued. Many simple algorithms are useful – even some that are trivial to write. Why bother to write new code when you can use what others have written and debugged for you, however simple? When it comes to simplicity and utility, copy() finds() a run for its money. The STL provides three versions of copy:

| Copy operations |
|---|
| copy(b,e,b2) Copy [b:e) to [b2:b2+(e–b)). |
| unique_copy(b,e,b2) Copy [b:e) to [b2:b2+(e–b)); suppress adjacent copies. |
| copy_if(b,e,b2,p) Copy [b:e) to [b2:b2+(e–b)), but only elements that meet the predicate p. |

# 21.7.1 Copy

The basic copy algorithm is defined like this:

```
template<class In, class Out> Out copy(In first, In last, Out res)
{
 while (first!=last) {
 *res = *first; // copy element
 ++res;
 ++first;
 }
 return res;
}
```

Given a pair of iterators, copy() copies a sequence into another sequence specified by an iterator to its first element. For example: