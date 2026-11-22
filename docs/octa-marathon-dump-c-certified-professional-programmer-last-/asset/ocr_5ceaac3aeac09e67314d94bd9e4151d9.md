```
}
};
```

```
template <class T>
class A {
T _v;
public:
A() {}
A(T v): _v(v){}
T getV() { return _v; }
void add(T & a) { _v+=a; }
};
```

```
int main()
{
A<int> b(2);
A<C>a (5);
Cc;
a.add(c);
cout << a.getV() <<endl;
return 0;
}
```

A. program will display:2
B. program will not compile