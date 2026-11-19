![](bbox=[0.105, 0.072, 0.895, 0.392])

FIGURE 20.3: This is a UML diagram of the main types in the `scala.collection.mutable` package. This image is significantly simplified. If you look in the API you will see that most of the types inherit from multiple other types.

those methods are missing and looks for an implicit conversion that will give a type that has the needed methods. In this case, the conversion will be to StringOps.

There are a number of different types listed under Map as well. Two of these are optimized specifically to work with Int and Long. For most applications the HashMap will probably be ideal. The details of HashMap are beyond the scope of this book. You should cover those in a course on data structures. We will cover possible implementations of the TreeMap in chapter 29.

# 20.1.2 scala.collection.mutable

The last package under `scala.collection` that we will concern ourselves with right now is the `scala.collection.mutable` package. As the name implies, this package includes collections that are mutable. This is the most extensive of the three packages. It is worth scanning through the API to look at the various types in this package and to see what they are used for. Figure 20.3 shows a UML diagram with the main types in this package.

The fact that these types are mutable implies that they include methods that will change their values. When using them you need to try to remember that the “standard” methods, those we have been using regularly to this point, are still non-mutating methods. For example, `filter` does not change the contents of a collection, even if the collection is mutable. Instead, they introduce a few additional methods that do perform mutations. We’ll talk about these a bit more below.

It is also worth noting that one of the mutable types is `ArrayOps`. This class is much like `StringOps`. In truth, the `Array` type that we have been using is `scala.Array` and it has very few methods defined on it. When you use the various sequence operations an implicit conversion is invoked to convert the `Array` object to an `ArrayOps` object.