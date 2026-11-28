```
val globRE = new Regex("^" + glob
.replace("\\", "\\\\")
...
.replace("^", "\\^") + "$")
def matchesPath(path: Path) =
globRE.findFirstIn(path.name).isDefined
```

# 10.3.1 Remarks on a (non) pure-Scala implementation

Returning to the questions, the digression from a pure-Scala approach was not entirely on purpose. We believe it reflects a real-world situation. There are several reasons why we might act similarly in other situations.

+   - We are so used to programming in Java that the necessary ingredients for an algorithm are almost seen in front of our eyes in JDK terms. This kind of behavior may persist even after one goes beyond the level of a *beginner Scala programmer*. Although there is no study to analyze the relevant behavior, a possible factor playing a key role is how much is the percentage of coding divided between Java and Scala.
+   - We are new to Scala programming, coming immediately from a Java background. As in the previous case, familiar classes from the JDK and relevant coding idioms are recalled easily and on-the-spot.
+   - The Scala library itself lacks the necessary features. This is not uncommon these days. In fact, one may argue that Scala still needs more libraries to reach a critical mass that would make it “feature-full”. In such a case, we will inevitably have to resort either to the JDK or to some external Java library.
+   - The Scala library incorporates the necessary features, but in a not very satisfactory way. Here, satisfactory may mean different things to different people:
+     - fast
+     - well-designed
+     - thorough
+     - memory-efficient
+     - understandable

to name a few. A combination of the above is also possible.

The “understandable” part is quite interesting. Scala, being an object-functional language, is different from current mainstream programming. A programmer who has been taught to think in a certain style or a particular language, may find it difficult to grasp the essence of this blend of object-oriented and functional programming. It may even feel “unnatural” during the very first steps. In those moments, techniques and code from a previous language, like Java, may come in handy.