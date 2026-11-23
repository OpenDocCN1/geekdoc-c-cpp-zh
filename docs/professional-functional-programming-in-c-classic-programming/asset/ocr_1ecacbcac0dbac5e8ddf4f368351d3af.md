```
get {
    return value;
}

public static readonly UnbalancedBinaryTree<T> Empty =
    new UnbalancedBinaryTree<T>() ;
public UnbalancedBinaryTree() {
    isEmpty = true;
}

public UnbalancedBinaryTree(UnbalancedBinaryTree<T> left,
    T value, UnbalancedBinaryTree<T> right) {
    this.left = left;
    this.right = right;
    this.value = value;
}

public static UnbalancedBinaryTree<T> Insert(T value,
    UnbalancedBinaryTree<T> tree) {
    if (tree.IsEmpty) {
        return new UnbalancedBinaryTree<T>(Empty, value, Empty);
    } else {
        int compareResult = Comparer<T>.Default.Compare(value, tree.Value);
        if (compareResult < 0) {
            return new UnbalancedBinaryTree<T>(
                Insert(value, tree.Left),
                tree.Value,
                tree.Right);
        } else if (compareResult > 0) {
            return new UnbalancedBinaryTree<T>(
                tree.Left,
                tree.Value,
                Insert(value, tree.Right));
        } else {
            return tree;
        }
    }
}

public UnbalancedBinaryTree<T> Insert(T value) {
    return UnbalancedBinaryTree<T>.Insert(value, this);
}
...
```

code snippet UnbalancedBinaryTree.cs

An interesting thing to observe in this simple example is that the .NET type system doesn't allow
you to put a useful constraint on the type used with the tree. There is a logical constraint: only
those types that can be compared using the `Comparer<T>` standard mechanism are going to
work. But `Comparer<T>` tries at least two different interfaces to do its job: `IComparable<T>` and
`IComparable`. It is impossible to put a constraint on the class that says “type T must implement
either `IComparable<T>` or `IComparable`.”