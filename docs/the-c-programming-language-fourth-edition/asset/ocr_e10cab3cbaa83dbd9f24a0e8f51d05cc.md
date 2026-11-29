```
}
```

Since use() doesn’t know about Vector_containers but only knows the Container interface, it will work just as well for a different implementation of a Container. For example: class List_container : public Container { // List_container implements Container std::::list<double> ld;

```
// (standard-librar y) list of doubles (§4.4.2)
```

```
public:
```

```
List_container() {}
```

```
// empty List
```

```
List_container(initializer_list<double> il) : ld{il} {}
```

```
~List_container() {}
```

# Section 3.2.2

# Abstract Types

67

```
double& operator[][int i];
int size() const { return ld.size(); }
};
```

```
double& List_container::operator[][int i)
{
for (auto& x : ld) {
if (i==0) return x;
```