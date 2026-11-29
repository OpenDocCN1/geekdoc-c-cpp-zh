```
void List<T>::print_all() const
{
for (Link<T> * p = head; p; p=p->suc)
// p depends on T
cout << *p; // << depends on T
}
```

Errors that relate to the use of template parameters cannot be detected until the template is used.

For example:

```
class Rec {
string name;
string address;
};
```

# Section 23.3.2

# Error Detection

675

```
void f(const List<int>& li, const List<Rec>& lr)
{
li.print_all();
lr.print_all();
}
```