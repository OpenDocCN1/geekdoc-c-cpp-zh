# Chapter 20

# Other Collection Types

+   20.1 The scala.collection Packages ......... 497
+   20.1.1 scala.collection.immutable ......... 498
+   20.1.2 scala.collection.mutable ......... 500
+   20.2 Sets ......... 501
+   20.2.1 Running Through Sets ......... 502
+   20.2.2 Mutable vs. Immutable ......... 502
+   20.2.3 Using a Set ......... 504
+   20.3 Maps ......... 505
+   20.3.1 Looping Through a Map ......... 507
+   20.3.2 Using Maps ......... 508
+   20.4 Buffers ......... 510
+   20.5 Collections as Functions ......... 512
+   20.6 Project Integration ......... 512
+   20.6.1 Commands ......... 512
+   20.6.2 Adding Drawables ......... 515
+   20.7 End of Chapter Material ......... 517
+   20.7.1 Summary of Concepts ......... 517
+   20.7.2 Exercises ......... 517
+   20.7.3 Projects ......... 518

Back in chapter 7 we talked about the most basic sequence collections in Scala, the Array and the List. Since then we have seen other similar types. These collections share a large number of different methods that we have used to great effect. The sequences are not the only type of collection though. The Scala collections library is far more extensive than what we have seen so far. In this chapter we will examine the inheritance hierarchy of the entire collections library and look at three other types of collections in detail.

# 20.1 The scala.collection Packages

At this point you have likely seen in the Application Programming Interface (API) that there are a number of packages that start with scala.collection including one called simply scala.collection. A class diagram showing the inheritance relationships in this top-level package is shown in figure 20.1. At the top of the hierarchy is the Traversable[A] type. This is a trait that underlies the rest of the hierarchy and can be used to represent anything that has the capability of running through it.

Below Traversable[A] is the Iterable[A] trait. As the name implies, this type, and its subtypes, have the ability to provide Iterators. Anything that is Iterable[A] will have a method called iterator that will give you an Iterator[A]. Though not shown in