on how to find things. If it sees the name of a type or value that is not declared locally, it will look in things that have been imported to see if it can find it there. The basic syntax of an import statement is to have the keyword import followed by what you want to import. To make it easy to use scala.io.Source you can do the following.

```
import scala.io.Source
```

After putting in this line, you can just use the name Source instead of the fully specified name and Scala will know what you mean.

The import statement in Scala is very flexible and powerful. You can use import anywhere you want and it will be in effect from that point down to the end of the current code block. So imports have the same scope as other declarations. If it appear inside of curly braces, it will only be in effect inside those curly braces. In many instances, you will want to import everything in a package (or other structure). You can tell Scala that you want to do this by using an underscore as a wild card. For example, this line would bring everything in the scala.io package into scope.

```
import scala.io._
```

You can also import several things with a single line by grouping what you want to import in curly braces. If you wanted to have the Source class and the BufferedSource class from the scala.io package, but no other classes, you could use a line like this.

```
import scala.io.{Source, BufferedSource}
```

There are a number of other possibilities for import in Scala that we will consider later when they are significant to us.

By default, Scala always includes three imports for every file.

```
import java.lang._
import scala._
import Predef._
```

The first one being all the standard classes from Java into scope. This is the only default import in the Java language. It also imports the basic scala package and then all the contents of the object scala.Predef. This last one is the reason you can use functions like readInt() as easily as you can.

The last import demonstrates something else about Scala packages, they are truly nested. That last import could also be written in this way.

```
import scala.Predef._
```

However, because the line above it imports the contents of the scala package, that can be left off. The implicit import of scala.. also means that we can refer to scala.io.Source as just io.Source in either an import or in normal usage. Because io.Source really is not that much longer than Source, you might not even feel a need to include the import.

You can see the full structure of packages for Scala by looking at the Application Programming Interface (API) on the Scala website (http://www.scala-lang.org/). The API is a very helpful resource in general. It lists all of the methods on everything that is in the standard libraries. By the time we are done with this book, you should have the ability to go to the API and look up any functionality that you might need. For now there are quite a few things that won't make sense because there is more for us to learn.