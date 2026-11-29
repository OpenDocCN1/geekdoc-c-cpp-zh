If a member type does not depend on all the template class's parameters, the nonmember version can be preferable; see §23.4.6.3.

If the nested class is not generally useful by itself and the enclosing class needs access to its representation, declaring the member class a **friend** (§19.4.2) may be a good idea: `template<class T> class List;`

```
template<class T>
class Link3 {
friend class List<T>;
// only List<T> can access Link<T>
T val;
Link3* next;
};
```

# Section 20.5
Access Control

```
template<class T>
class List {
private:
Link3<T> * free;
// ...
};
```