# ### 32.4.3 count()

| | count (§iso.25.2.9) |
|---|---|
| x=count(b,e,v) | x is the number of elements *p in [b:e) such that v==*p |
| x=count_if(b,e,f) | x is the number of elements *p in [b:e) such that f(*p) |

For example:

```
```cpp
void f(const string& s)
{
    auto n_space = count(s.begin(),s.end(),' ');
    auto n_whitespace = count_if(s.begin(),s.end(),isspace);
    // ...
}
```
```

The isspace() predicate (§36.2) lets us count all whitespace characters, rather than just space.

# ### 32.4.4 find()

The find() family of algorithms do linear searches for some element or predicate match:

| | The find Family (§iso.25.2.5) |
|---|---|
| p=find(b,e,v) | p points to the first element in [b:e) such that *p==v |
| p=find_if(b,e,f) | p points to the first element in [b:e) such that f(*p) |
| p=find_if_not(b,e,f) | p points to the first element in [b:e) such that !f(*p) |
| p=find_first_of(b,e,b2,e2) | p points to the first element in [b:e) such that *p==*q for some q in [b2:e2) |
| p=find_first_of(b,e,b2,e2,f) | p points to the first element in [b:e) such that f(*p,*q) for some q in [b2:e2) |
| p=adjacent_find(b,e) | p points to the first element in [b:e) such that *p==*(p+1) |
| p=adjacent_find(b,e,f) | p points to the first element in [b:e) such that f(*p,*(p+1)) |
| p=find_end(b,e,b2,e2) | p points to the last *p in [b:e) such that *p==*q for an element *q in [b2:e2) |
| p=find_end(b,e,b2,e2,f) | p points to the last *p in [b:e) such that f(*p,*q) for an element *q in [b2:e2) |

The algorithms find() and find_if() return an iterator to the first element that matches a value and a predicate, respectively.

```
```cpp
void f(const string& s)
{
    auto p_space = find(s.begin(),s.end(),' ');
    auto p_whitespace = find_if(s.begin(),s.end(),isspace);
    // ...
}
```
```

The find_first_of() algorithms find the first occurrence in a sequence of an element from another sequence. For example: