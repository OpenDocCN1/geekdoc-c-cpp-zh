# Chapter 11

# Language Updates

Now that we have seen the big four and a handful of smaller but still valuable features, namely the spaceship operator, the new ways of formatting a string in C++, the updates to lambdas, and, of course, the improvements in the STL, it is time to look at some smaller language updates that have the potential to influence your daily coding, maybe faster than adjusting to a larger feature.

# 11.1 Range-based for-loops with initializers

We start with something, I think, every program consists of, loops. The most important thing about loops is that they must be carefully written to avoid an unwanted infinite loop. Another good practice is to use narrow scopes for all variables. This has always been a reason for choosing for loops over while loops. A missing piece until C++11 was a simple way to iterate over, for example, a std::vector. We have had this ability with range-based for-loops since C++11. Such loops make our code compact and easy to read and prevent errors in many cases. That is all probably no news.

# 11.1.1 Using a counter-variable in a range-based for-loop

One piece was still missing. Have a look at the following code: