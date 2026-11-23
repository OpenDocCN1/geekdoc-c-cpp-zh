
type (as you will see later) has a choice of implementing just one of the two functions and the other one will then work automatically.

With the preceding declaration alone, the typeclass already makes its functions available. You can’t call them yet because there are no instances:

```
Main> isEqual Pizza Pizza

<interactive>:1:0:
    No instance for (MyEq Food)
      arising from a use of `isEqual' at <interactive>:1:0-18
    Possible fix: add an instance declaration for (MyEq Food)
    In the expression: isEqual Pizza Pizza
    In the definition of `it': it = isEqual Pizza Pizza
Main>
```

It is possible, however, to see the type of the `isEqual` function:

```
Main> :type isEqual
isEqual :: (MyEq a) => a -> a -> Bool
Main>
```

You need to create instances of a typeclass for specific types to declare “this type is now among those which can do what is required by this typeclass” — in this case, perform equality comparisons. Here’s a typeclass instance of `MyEq` for the type `Food`:

```
instance MyEq Food where
    isEqual Pizza Pasta = True
    isEqual Pizza Pizza = True
    isEqual Chips Chips = True
    isEqual _ _ = False
```

In fact, because you already have the function `isEqualFood`, which performs equality comparisons for the `Food` data type, you could just refer to that function in the typeclass instance:

```
instance MyEq Food where
    isEqual = isEqualFood
```

Now that the instance exists, it is possible to compare values of type `Food` through the `MyEq` typeclass, using `isEqual` instead of `isEqualFood`:

```
Main> isEqual Pizza Chips
False
Main> isEqual Pizza Pizza
True
Main>
```

It is also possible to create typeclass instances of `MyEq` for other types, including standard types:

```
instance MyEq Bool where
    isEqual True True = True
    isEqual False False = True
    isEqual _ _ = False
```

```
Main> isEqual True True
True
Main> isEqual True False
False
Main>
```

For equality comparison, Haskell already has a typeclass, which is called Eq. It is very similar to MyEq, with the major exception that the comparison function itself is not called isEqual, instead it is called (==). The operator == itself is an infix function in Haskell, declared by the typeclass Eq. In the same way, lots of standard behavior is described in typeclasses.

Up to this point, you might associate typeclasses with two constructs from the object oriented world: interfaces and abstract base classes. In reality there are many differences.

It is correct that typeclasses, similar to interfaces, can declare a number of functions that need to be available for the typeclass to be satisfied. However, interfaces can't contain implementation code. Abstract base classes can contain code and specify implementation requirements at the same time, but a data type that fulfills the contract defined by an abstract base class must be derived from that base class.

As the example MyEq instance for the Bool type has shown, typeclass instances can be created outside of, and totally independent from, the type to which they apply. There are three clearly separated tasks in fully implementing a type with typeclass support:

- 1. Obtain a type — create it, or perhaps you've already got it.
- 2. Decide on a typeclass, that is, a behavior you think this type should support — again, perhaps you need to create that typeclass, but you can just use one somebody else has already created.
- 3. Create a typeclass instance that defines how, with the help of which functions, the type is going to satisfy the requirements of the typeclass.

The freedom resulting from the separation of these three steps is one of the most important reasons for the power of typeclasses.

Another reason is that the type inference mechanisms in the Haskell compiler can use typeclasses to infer, instead of actual types. For instance, here's a simple add function in Haskell, and its inferred type information from the console:

```
add x y = x + y

...

Main> :type add
add :: Num a => a -> a -> a
Main>
```

The type information indicates that the type a, which is the type of both arguments as well as the return value for the add function, has a constraint: it needs to be a member of the typeclass Num. In other words, it needs to be part of the class of types that support the requirements of the Num typeclass. The reason for this is that Haskell finds the function (+), the infix operator, defined in the typeclass Num, so it infers that the types used as arguments to that function must be members of Num.

As a result of this, it's possible to use the add function with various different types:

```
Main> add 10 20
30
Main> add 7.6 3.9
11.5
```

That isn't possible in .NET because every variable must have a known type on the CLR level. Of course that type can be an interface, but interfaces can't implement operators, and they are also not inferred in the same way, automatically.

## WHAT'S IN A MONAD?

In Haskell, Monad is a typeclass. Here's what it looks like:

```
class Monad m where
  (>>=) :: m a -> (a -> m b) -> m b
  return :: a -> m a
```

Granted, at a glance this doesn't explain much. But the important thing is to recognize that a monad is a particular typeclass, in other words, Monad describes a particular class of types. It is the class of types that support the two rather cryptic functions (>>=) (this is usually pronounced “bind”) and return.

To illustrate the requirements that are declared by the Monad typeclass, here's an implementation of a C# interface with a very similar set of two functions:

```
public interface IMonad<A> {
  IMonad<B> Return(A val);
  IMonad<B> Bind<B>(Func<A, IMonad<B>> g);
}
```

It looks much simpler! The Return function takes a value of type A and returns an IMonad<A>. It wraps the value in the monad, so to speak. The bind function takes a delegate as an argument, which can receive a value of type A and returns an IMonad<B>. Bind itself also returns an IMonad<B>. In reality this interface is usually not used because the formalization it provides is regarded as too strict. For example, the process of wrapping a value in a monad, as described earlier by the Return function, might be implemented as a constructor call in object oriented C#. The two functions also could be implemented as static methods, perhaps extension methods elsewhere, instead of being instance methods in the type itself.

To summarize the theoretical part: a monad is an abstraction of a certain system, consisting of some sort of data encapsulation (hence the wrapping of `a` in `Monad<a>`), and a declared set of functions that work with that particular data.

## WHY DO A WHOLE ABSTRACTION?

As usual, concrete examples of the abstraction will help you understand why an abstraction makes sense. In Haskell there's a monad called maybe, which will be the subject of the first example. Consider this code:

```
var tree = new FCSColl::UnbalancedBinaryTree<string>( );
tree = tree.Insert("Paul");
tree = tree.Insert("Adam");
tree = tree.Insert("Bernie");
tree = tree.Insert("Willy");
tree = tree.Insert("Suzi");
Console.WriteLine(tree);
```

This instantiates an immutable tree with a few string values. You could now try to access those values by following the path along the tree branches:

```
Console.WriteLine(tree.Left.Left.Left.Value);
```

The problem is that this is unsafe. In the example, the structure of the tree would be such that the third `Left` evaluation throws an exception because there's no branch to follow at that point. To be on the safe side, you'd have to write a much more verbose algorithm:

```
static string GetThirdLeftChild(FCSColl::UnbalancedBinaryTree<string> tree) {
    if (tree != null) {
        if (tree.Left != null) {
            if (tree.Left.Left != null) {
                if (tree.Left.Left.Left != null) {
                    return tree.Left.Left.Left.Value;
                } else {
                    return "No such child";
                }
            } else {
                return "No such child";
            }
        } else {
            return "No such child";
        }
    } else {
        return "No such child";
    }
}
```
