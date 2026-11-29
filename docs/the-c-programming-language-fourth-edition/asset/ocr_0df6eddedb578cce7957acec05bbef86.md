```
left_child = p;
else
// ...
}
// ...
};
```

```
template<typename Val>
struct Node : Node_base<Node<Val>> {
// use derived class as part of its own base
Val v;
Node(Val vv);
// ...
};
```

Here, we pass the derived class Node<Val> as a template argument to its own base (Node_base).

That allows Node_base to use Node<Val> in its interfaces without even knowing its real name!

Note that the layout of a Node is compact. For example, a Node<double> will look roughly equivalent to this:

```
struct Node_base_double {
double val;
```