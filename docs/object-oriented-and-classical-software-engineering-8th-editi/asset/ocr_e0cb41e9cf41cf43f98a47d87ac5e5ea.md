# FIGURE 15.17
A Java implementation of a tree hierarchy.

```
class RootedTreeClass
{
    ...
    void displayNodeContents (Node a);
    void printRoutine (Node b);
    // method displayNodeContents uses method printRoutine
    //
    ...
}

class BinaryTreeClass extends RootedTreeClass
{
    ...
    void displayNodeContents (Node a);
    // method displayNodeContents defined in this class uses
    // method printRoutine inherited from ClassRootedTree
    //
    ...
}

class BalancedBinaryTreeClass extends BinaryTreeClass
{
    ...
    void printRoutine (Node b);
    // method displayNodeContents (inherited from BinaryTreeClass) uses this
    // local version of printRoutine within class BalancedBinaryTreeClass
    //
    ...
}
```

Therefore, the actual code (method printRoutine) executed when displayNodeContents is invoked within instantiations of BinaryTreeClass is different from what is executed when displayNodeContents is invoked within instantiations of BalancedBinaryTreeClass. This holds notwithstanding that the method displayNodeContents itself is inherited, unchanged, by BalancedBinaryTreeClass from BinaryTreeClass. Therefore, even if method displayNodeContents has been thoroughly tested within a BinaryTreeClass object, it has to be retested from scratch when reused within a BalancedBinaryTreeClass environment. To make matters even more complex, there are theoretical reasons why it needs to be retested with different test cases [Perry and Kaiser, 1990].

It must be pointed out immediately that these complications are no reason to abandon the object-oriented paradigm. First, they arise only through the interaction of methods (displayNodeContents and printRoutine in the example). Second, it is possible to determine when this retesting is needed [Harrold, McGregor, and Fitzpatrick, 1992].

Suppose an instantiation of a class has been thoroughly tested. Any new or redefined methods of a subclass then need to be tested, together with methods flagged for retesting