```
root.add_right(p);
}
}
```

However, it is not easy for a user to keep the structure of a tree reasonable. Typically, we would like to let the tree take care of that by implementing a tree-balancing algorithm. However, to balance a tree so that you can search it efficiently, the balancer needs to know the user's values.

How do we add a balancer to our design? We could hardwire the balancing strategy into Node_base and let Node_base “peek” at the user data. For example, a balanced tree implementation, such as the standard-library map, (by default, requires that a value type provides a less-than operation. That way, the Node_base operations can simply use < : template<typename N>

```
struct Node_base {
static_assert(Totally_ordered<N>(), "Node_base: N must have a <");
N* left_child;
N* right_child;
Balancing_info bal;
Node_base();
void insert(N& n)
{
if (n<left_child)
// ... do something ...
else
// ... do something else ...
```