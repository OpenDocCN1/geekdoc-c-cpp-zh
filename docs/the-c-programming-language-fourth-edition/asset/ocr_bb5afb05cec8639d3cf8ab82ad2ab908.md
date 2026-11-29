```
void f()
{
initializer_list<int> lst {1,2,3};
cout << *lst.begin() << "\n";
*lst.begin() = 2;
// error : lst is immutable
cout << *lst.begin() << "\n";
}
```

In particular, having a {} -list be immutable implies that a container taking elements from it must use a copy operation, rather than a move operation.

The lifetime of a {} -list (and its underlying array) is determined by the scope in which it is used (§6.4.2). When used to initialize a variable of type initializer_list<T> , the list lives as long as the variable. When used in an expression (including as an initializer to a variable of some other type, such as vector<T> ), the list is destroyed at the end of its full expression.

# 11.3.2 Qualified Lists

The basic idea of initializer lists as expressions is that if you can initialize a variable x using the ptg10564057

notation

```
T x {v};
```

then you can create an object with the same value as an expression using T{v} or new T{v}. Using new places the object on the free store and returns a pointer to it, whereas “plain T{v}” makes a temporary object in the local scope (§6.4.2). For example: