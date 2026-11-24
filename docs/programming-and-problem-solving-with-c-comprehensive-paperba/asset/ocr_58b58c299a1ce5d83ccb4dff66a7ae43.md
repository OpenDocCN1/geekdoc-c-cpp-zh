# Problem-Solving Case Study

+   - THREE of SPADES
+   - SEVEN of SPADES
+   - SIX of SPADES
+   - THREE of DIAMONDS
+   - SEVEN of DIAMONDS
+   - QUEEN of DIAMONDS
+   - EIGHT of SPADES
+   - KING of CLUBS
+   - FOUR of HEARTS
+   - QUEEN of HEARTS
+   - ACE of SPADES
+   - KING of HEARTS
+   - ACE of DIAMONDS
+   - JACK of CLUBS
+   - THREE of HEARTS
+   - FIVE of SPADES
+   - NINE of DIAMONDS

The deck has 0 cards.

# Testing and Debugging

One of the advantages of working with the STL is that the classes and algorithms it provides have already been thoroughly tested. It's easy, however, to let this fact give you a false sense of security. In this chapter, we've been able to touch on only the highlights of the STL; there are many more features that we haven't seen. For example, many of the operations and constructors are overloaded by other versions or have default parameters. A mistake in writing a call may not trigger a compiler error, but instead call a version of an operation with which you're not familiar. If you will work extensively with the STL, it is important to have access to a complete reference for the STL, and to take the time to understand the sometimes cryptic notation of templatized functions and parameters.

When testing a program that uses a container, we must watch out for some special cases. Obviously, attempting to operate on an empty container and going beyond the bounds of the container are among those situations. Also watch for iterators that are moving the wrong direction or by the wrong distance on each step. Popping the first element off of a stack or queue at the start of a loop results in the equivalent of an off-by-one error, because the first element of the container is never processed. Be aware of the special properties and boundary conditions associated with each type of container you are using, and take the time to design tests that ensure your code is not inadvertently violating them.