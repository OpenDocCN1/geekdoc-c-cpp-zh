```
for (auto& x : c)
op(*x); // pass op() a reference to each element pointed to
}
```

Now, we can write a version of user() from §3.2.4 without writing a set of _all functions: void user()

```
{
vector<unique_ptr<Shape>> v;
while (cin)
v.push_back(read_shape(cin));
for_all(v,[] (Shape& s) { s.draw(); });
// draw_all()
for_all(v,[] (Shape& s) { s.rotate(45); });
// rotate_all(45)
}
```

I pass a reference to Shape to a lambda so that the lambda doesn't hav e to objects are stored in the container. In particular, those for_all() calls would still work if I changed v to a vector<Shape*> .

# 3.4.4 Variadic Templates

A template can be defined to accept an arbitrary number of arguments of arbitrary types. Such a template is called a variadic template. For example:

```
template<typename T, typename ... Tail>
```