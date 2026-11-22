```
// not the bottommost row
// left child is 2*i+1, right child is 2*i+2
// parent is (i-1)/2
nodes[i] = Node<VALUE>::T(i, gnodes[2*i+1], gnodes[2*i+2]);
}
}
/** root node
Node<VALUE>::T tree = Node<VALUE>::T(0, gnodes[1], gnodes[2]);
nodes[0] = tree;
TIMERSTART(init)
// TIMERSTART(print)
// tree.traverse();
// TIMERSTOP(print)
TIMERSUM(sum);
VALUE_T sum = 0;
// this is a lambda closure capturing the variable sum from its
// outer scope by using the [&] syntax
tree.traverse([&](auto aval){sum += aval;});
std::cout << ("n(n-1)/2) << " ?= " << sum << std::endl;
TIMERSTOP(sum)
/** auto func = [](auto &avl){std::cout << val << std::endl;};
auto func = [](auto &avl){
for (uint64_t i = 0; i < iterations; ++i)
val = std::pow(val, 1.1);
};
}
TIMERSUM(sequential)
tree.traverse(func);
TIMERSTOP(sequential)
TIMERSUM(parallel)
#pragma omp parallel
{
#pragma omp single
{
#pragma omp task
tree.traverse(func, true);
} // implicit barrier here
}
TIMERSTOP(parallel)
TIMERSTOP(overall)
}
```

Listing 6.17: OpenMP Tasking Tree Traversal.

In Lines 10–40, we define a class template that represents one node of the tree. For convenience, all its members are defined as public, although they would be private in production code. Moreover,