![](bbox=[0.28, 0.08, 0.72, 0.25])

Figure 11.1 A test tree for studying iteration.

fetching the next one. Instead, the collection itself is responsible for these tasks, by providing the proper `foreach` method. The compiler just checks for the existence of the `foreach` method without the need for a class to conform to a particular trait.

```
trait Traversable[A] {
  def foreach[U](f: T => U): Unit
}
```

and makes it the fundamental trait which any collection class must implement. According to the relevant *Scala Improvement Document*:1

At the top of this [the collection] hierarchy, is trait `Traversable`. Its only abstract operation is `... foreach ...`. The operation is meant to traverse all elements of the collection and apply given operation `f` to each element. The application is done for its side effect only; in fact, any function result of `f` is discarded by `foreach`.

# 11.1.3 Test trees and expected search results

In order to have a common language and setup, we assume we are interested in the tree shown in Figure 11.1. The easiest way to realize this tree is to create a directory structure that is an exact match. Under Unix, this can easily be accomplished in the command prompt:

```
$ mkdirhier 1/2/3 1/2/4/5 1/6/7 1/6/8
$ tree 1
```

1 Scala Improvement Documents, or SIDs in short, describe the rationale, design, implementation and usage of a Scala feature. They are part of a process open to the community whose role is to promote the improvement of the language. The SID we refer to is number three, revision four.