A splice() operation does not copy element values and does not invalidate iterators to elements. For example:

```
list<int> lst1 {1,2,3};
list<int> lst2 {5,6,7};
auto p = lst1.begin();
+++p; // p points to 2
auto q = lst2.begin();
+++q; // q points to 6
lst1.splice(p,lst2); // lst1 is now {1,5,6,7,2,3}; lst2 is now {}
// p still points to 2 and q still points to 6
```

A forward_list cannot access the element before one pointed to by an iterator (it does not have a predecessor link), so its emplace(), insert(), erase(), and splice() operations operate on the position after an iterator:

# Operations for forward_list<T> ($iso.23.3.4.6)

```
p2=lst.emplace_after(p,args)
```

Emplace element constructed from args after p;

p2 points to the new element

```
p2=lst.insert_after(p,x)
```

Insert x after p; p2 points to the new element

```
p2=lst.insert_after(p,n,x)
```