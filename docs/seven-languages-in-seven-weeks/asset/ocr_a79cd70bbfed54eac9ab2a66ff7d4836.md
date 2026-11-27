straight. With each pass, I'll show what happens when Prolog tries to prove the next subgoal.

+   Start with this:

```
concatenate([1, 2, [3], What)
```

+   The first rule doesn't apply, because [1, 2] is not an empty list. We unify to this:

```
concatenate([[1|2]], [3], [1|Tail2-A]) :concatenate([2], [3], [Tail2-A])
```

Everything unifies but the second tail. We now move on to the goals. Let's unify the right side.

+   We try to apply the rule concatenate([2], [3], [Tail2-A]). That's going to give us this:

```
concatenate([2|[]], [3], [2|Tail2-B]) :concatenate([], [3], Tail2-B)
```

Notice that Tail2-B is the tail of Tail2-A. It's not the same as the original Tail2. But now, we have to unify the right side again.

+   concatenate([], [3], Tail2-C) :concatenate([], [3], [3]) .

+   So, we know Tail2-C is [3]. Now, we can work back up the chain. Let's look at the third parameter, plugging in Tail2 at each step. Tail2-C is [3], which means [2|Tail2-2] is [2, 3], and finally [1|Tail2] is [1, 2, 3]. What is [1, 2, 3].

Prolog is doing a lot of work for you here. Go over this list until you understand it. Unifying nested subgoals is a core concept for the advanced problems in this book.

Now, you've taken a deep look at one of the richest functions in Prolog. Take a little time to explore these solutions, and make sure you understand them.

# What We Learned in Day 2

In this section, we moved into the basic building blocks that Prolog uses to organize data: lists and tuples. We also nested rules, allowing us to express problems that you might handle with iteration in other languages. We took a deeper look at Prolog unification and how Prolog works to match up both sides of a :- or =. We saw that when we're writing rules, we described logical rules instead of algorithms and let Prolog work its way through the solution.

We also used math. We learned to use basic arithmetic and nested subgoals to compute sums and averages.