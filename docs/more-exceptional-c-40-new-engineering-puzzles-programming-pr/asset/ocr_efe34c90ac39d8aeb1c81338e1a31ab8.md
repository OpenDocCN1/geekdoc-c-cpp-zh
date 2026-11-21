# # Item 7: Using vector and deque
**DIFFICULTY: 3**

What is the difference between vector and deque? When should you use each one? And how can you properly shrink such containers when you no longer need their full capacity? These answers and more, as we consider news updates from the standards front.

+   1. In the standard library, vector and deque provide similar services. Which should you typically use? Why? Under what circumstances would you use the other?

+   2. What does the following code do?

```
vector<> c( 10000 );
c.erase( c.begin()+10, c.end() );
c.reserve( 10 );
```

+   3. A vector or deque typically reserves extra internal storage as a hedge against future growth, to prevent too-frequent reallocation as new elements are added. Is it possible to completely clear a vector or deque (that is, not only remove all contained elements, but also free all internally reserved storage)? Demonstrate why or why not.

Warning: Answers 2 and 3 may be subtle. Each has a facile answer, but don't stop at the surface: try to be as detailed as possible.

# ## SOLUTION

This Item answers the following questions:

+   - Can you use a vector interchangeably with a C-style array (say, with an existing function that expects an array)? How? What are the issues?

+   - Why would you usually prefer using a vector instead of a deque?

+   - How do you shrink a vector whose capacity has grown larger than you need? In particular, how do you “shrink-to-fit” (so that the vector’s size is just big enough to hold only its current contents, or clear a vector’s internal storage entirely (so that the vector is truly empty, with no contents and little or no under-the-covers preallocated storage)? Can the same technique be used for other containers?

# ### Using a vector as an Array: A Motivating Example

C++ programmers are strongly encouraged to use the standard vector template instead of C-style arrays. Using a vector is easier and safer than using an array, because a vector is a better-abstracted and better-encapsulated form of container—for example, a vector can grow and shrink as needed, whereas an array has a fixed size.