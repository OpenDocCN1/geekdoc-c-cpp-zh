
is not critical to the working of the class, giving up that much control is likely to cause problems down the line.

The alternative is to return an immutable copy from this method and then write other methods for adding or removing elements as needed. This could be implemented in the simplest terms with the following code.

```
def employees:Seq[Employee] = lEmployees.toSeq
def addEmployee(e:Employee) = lEmployee += e
def removeEmployee(index:Int) = lEmployee.remove(index,1)
```

With just this code there is not much of a benefit. However, if at some point you decide that you need to check conditions on new employees or to log when employees are removed, that will be easy to do. Using the original implementation, that would have been nearly impossible.

The general rule of thumb here is that mutable data should not be publicly viewable and any changes to mutable data should go through methods that have a chance to limit access or do something in response to it. While the ability to define special member assignment methods in Scala makes it reasonable to have public var members, care should still be taken in regards to how mutable members are shared with outside code.

## 27.2.8 Push Down or Pull Up Field or Method

Imagine for a moment that the drawing program were originally constructed without writing a DrawLeaf class. In that situation, the types such as DrawRectangle and DrawEllipse would include all the methods currently located in DrawLeaf. This would be a significant amount of code duplication. Somewhere between the second and third time that the many methods of TreeNode were implemented in exactly the same way, we should have started to look for a better way to lay things out. That better way would have been to create and insert the DrawLeaf type between Drawable and all of its subtypes other than DrawTransform. After that class was created, the common method and fields should have been pulled up into that class. This action would have utilized the “Pull Up Field” and “Pull Up Method” refactoring methods.

These methods provide a simple way of dealing with any duplication of code that you find between different types inheriting from a common subtype. If all the subtypes have the same implementation, it is clear that the shared method implementation should be moved up to the common supertype. If only some share those methods, you should consider making a new intermediate type and moving the methods into that type.

There are also times when you want to do the opposite. You originally feel that a method will be implemented the same way for an entire hierarchy, only to realize later that most subtypes wind up overriding that method. This starts to have the smell of a refused bequest. In that situation, you should perform “Push Down Field” or “Push Down Method” to minimize the odor. If there are some common implementations, introduced intermediate types to hold the code. If a large number of the subtypes are going to override a method, you should strongly consider having it abstract in the highest level type that contains the method. The advantage of this is that because you know the highest implementations are going to be different, you force anyone who inherits from your type to do something with that method or member. This forces them to think about it and reduces the odds that they will accidentally inherit an inappropriate implementation that leads to challenging to find bugs.

## 27.2.9 Substitute Algorithm

The last refactoring to be considered in this chapter is “Substitute Algorithm.” There are many different reasons why your first choice of an algorithm for some part of a problem might not wind up being ideal. A simple example that the author dealt with was a sort algorithm for a small number of data values. By default, the built-in sort from the libraries was selected. It was easy to use, and it was a well-tuned, general purpose merge sort algorithm. One of the language library writers had certainly worked hard to make it efficient. However, when the full application was completed, performance turned out to be quite poor. Profiling indicated that an inordinate amount of time was being spent in the sort. A simple insertion sort written with the specific comparison required for that code was put in place instead. This switch of algorithm did not alter the final results of the program at all. However, it led to a remarkable improvement in speed.

When you first solve a problem you are likely to use whatever is easiest to write correctly. That is exactly what you should do because most of the time that will work best and be the easiest to maintain. There are situations where your initial guesses about the nature of the data will be incorrect and different approaches turn out to be significantly faster. Optimizing for speed is one of the last things you should do in developing a program and even then it should only be done when you know that it is required. A well-known quote from Donald Knuth is that “We should forget about small efficiencies, say about 97% of the time: premature optimization is the root of all evil”. [7] When you do come to realize that an early choice of algorithm is slowing things down in an unacceptable way, do not be afraid to refactor the code and put in a different algorithm that is better suited for the specific task at hand.

## 27.3 End of Chapter Material

### 27.3.1 Summary of Concepts

- Smells
  - Something in the code that makes it less than ideal.
  - Sometimes related to a specific piece of code, but often deals with structure and includes many distributed elements.
  - They often build up over time as code is modified.
  - Make code harder to work with and maintain.

- Refactoring
  - The act of changing the structure of code or how it works without changing the end behavior.
  - Can be done to remove smells.
  - Also done to help change the structure of code to allow new features to be implemented.
  - Many IDEs include certain options for automatic refactoring.

### 27.3.2 Exercises

- 1. Test each of the different built-in refactoring options in Eclipse.
- 2. The website for the book has some examples of smelly code. Go through each one, figure out why it is smelly, and refactor it.

### 27.3.3 Projects

Instead of giving individual descriptions for each of the projects, this chapter has more of a general description. Go through the code you have written and find things that smell. When you find them, refactor them so that they do not smell.

Going forward, there will likely be projects that will force you to change some of the design aspects of your project. When those things come up, make sure that you refactor the code first, then add the new features. Strive to not mix steps. Do the refactoring and verify that the code works as it did before, then add it to it.

## Chapter 28

### Recursion

- 28.1 Refresher .................................................... 709
- 28.2 Project Integration: A Maze ............................ 710
- 28.2.1 Revisiting the Basic Approach ...................... 713
- 28.2.2 Graphical Editing ...................................... 714
- 28.2.3 Optimizing the Maze .................................. 716
- 28.3 Graph Traversals ......................................... 718
- 28.4 Divide and Conquer ....................................... 725
- 28.4.1 Merge Sort ............................................. 725
- 28.4.2 Quicksort .............................................. 727
- 28.4.3 Formula Parser ......................................... 730
- 28.5 End of Chapter Material .................................. 731
- 28.5.1 Summary of Concepts .................................. 731
- 28.5.2 Exercises .............................................. 732
- 28.5.3 Projects ............................................... 732

Recursion first appeared in this book in chapter 6 when it was used to provide basic iteration. This was extended upon in chapter 15 where the memory of the stack was utilized with recursive functions that call themselves more than once. This chapter will revisit the concept of recursion to help solidify it in your mind.1 The next three chapters will utilize recursion, making this an ideal time to provide a refresher and integrate it into our project.

#### 28.1 Refresher

A recursive function is nothing more than a function that calls itself. This means that it is defined in terms of itself. This seemingly circular type of definition works because all recursive functions need some form of base case where they do not call themselves. The other cases should progress toward the base case. Recursive functions that only call themselves once provide iteration and are typically replaced with loops in most programming languages.2

1. Recursion is a topic many students struggle with, but which is very powerful, so there is value in returning to it several times.

2. It is worth noting that even if a function only calls itself once, it can still benefit from being recursive if it does some work as it pops back up the stack. We will see examples of this in chapter 29.
