Now assume that the CherryTree class has a method called pick() that will retrieve a single cherry from the tree:

```
Cherry* CherryTree::pick()
{
    return new Cherry();
}
```

Code snippet from Cherry\CherryTree.b

In the BingCherryTree subclass, you may want to override this method. Perhaps Bing Cherries need to be polished when they are picked (bear with us on this one). Because a BingCherry is a Cherry, you could leave the method prototype as is and override the method as in the following example. The BingCherry pointer is automatically cast to a Cherry pointer.

```
Cherry* BingCherryTree::pick()
{
    BingCherry* theCherry = new BingCherry();
    theCherry->polish();
    return theCherry;
}
```

The implementation above is perfectly fine and is probably the way that the authors would write it. However, because you know that the BingCherryTree will always return BingCherry objects, you could indicate this fact to potential users of this class by changing the return type, as shown here:

```
BingCherry* BingCherryTree::pick()
{
    BingCherry* theCherry = new BingCherry();
    theCherry->polish();
    return theCherry;
}
```

Code snippet from Cherry\BingCherryTree.b

A good way to figure out whether you can change the return type of an overridden method is to consider whether existing code would still work. In the preceding example, changing the return type was fine because any code that assumed that the pick() method would always return a Cherry* would still compile and work correctly. Because a BingCherry is a Cherry, any methods that were called on the result of CherryTree's version of pick() could still be called on the result of BingCherryTree's version of pick().

You could not, for example, change the return type to something completely unrelated, such as void*. The following code will not compile because the compiler thinks that you are trying to override CherryTree::pick(), but cannot distinguish BingCherryTree's pick() method from CherryTree's pick() method because return types are not used in method disambiguation:

```
void* BingCherryTree::pick() // BUG!
{
    BingCherry* theCherry = new BingCherry();
```