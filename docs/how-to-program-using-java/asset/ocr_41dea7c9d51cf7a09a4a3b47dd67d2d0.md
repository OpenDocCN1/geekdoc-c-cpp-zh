![](bbox=[0.25, 0.08, 0.75, 0.25])

Java is big. As you learn more about it you will come to realise just how true this is. Java is a truly general-purpose programming language; you could use a program written in Java for just about anything from flying an airliner keeping track of numbers on a mobile phone. This is good, because you are going to learn a powerful language with many useful applications. But it is also bad because it's difficult to know where to start. There really is a lot going on in even the simplest Java program.

This chapter is your start with Java. This chapter provides you with a quick tour of the basic Java that we're going to learn about in this book. This is not all the Java in the book, and certainly not all the Java that there is, but it's a reasonable start. At this point I'm going to gloss over some of the details; the idea here is to give you a general feeling for what's going to come later.

In the last chapter we identified object types in a problem area. We identified their attributes and the types of those attributes. We also found some of their methods and used some pseudocode to design how these things might work. Now is the time to see how some of these things look in Java.

![](bbox=[0.25, 0.58, 0.75, 0.72])

To start, let's recap the object type we will model in Java in this chapter. The type is to be used to store the details of ducks on Mr Martinimre's reserve. You might want to go and check over the full details of this object type's attributes and methods at the end of the last chapter.

To keep things nice and simple we'll just worry about three attributes – name, age, and value. The types of the first two are easy to identify, and a string and integer respectively will be fine. The type to be used to store the value is slightly more complicated; this is actually an amount of money (and as such follows some special rules such as only having two places of decimals) but there is no handy type for that in Java. So we'll make do with using a simple floating-point value for that.