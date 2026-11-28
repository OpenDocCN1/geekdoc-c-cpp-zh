trait Matcher[T] extends (T => Boolean)

which is equivalent to

trait Matcher[T] extends Function1[T, Boolean]

Explore this way of modeling.

# 10.6 Any level down the hierarchy

Looking back at figure 10.4 and our implementations from that point on, we observe that we have not passed the one folder barrier. Our matches are always one folder down the hierarchy but no further, and that barrier is exactly what the star (*) operator of VFileWithStar does. We augment VFileWithStar with a double star (**) operator that descends the whole hierarchy at all levels and returns the matching files:

```
// continued
class VFileWithStar[T <: VFile[T]](file: T) {
  def **(matcher: FileMatcher): Iterable[T] = {
    def deep(f: T): Iterable[T] =
      f.children ++ f.children.flatMap(deep(_))

    deep(file) filter matcher.matches
  }
}
```

The workhorse is method deep. It is responsible for traversing the hierarchy at all levels and this is achieved by utilizing flatMap. The idea behind flatMap is to collect all the results and flatten them in a container which resembles the original. So, for each file, we obtain its children and for them we recursively obtain their children and concatenate the results. The rest of the job, that is returning a flattened Iterable of files, is done inside flatMap.

There is a catch, though, with the above approach. Note that, according to the last line of **, we first collect all the files and then we do the filtering. Over directory structures with a lot of files and folders, this can be very memory intensive, wasting resources that will be subsequently filtered out. At the expense of clarity, we can possibly patch the code to be more selective rather earlier during the traversing operation.

Exercise 10.5 Implement the aforementioned feature, in order to save memory resources. Hint: You must be careful not to reject folders as soon as possible, so some special treatment of them is needed. Will it be advantageous to use scala.Stream, so that the constructed lists are lazy? Explore possible alternatives with and without streams.