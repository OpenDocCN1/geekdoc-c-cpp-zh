# Expect three items

Johnson
Vaughan
Jackson

Figure 9.9: Repeated text generated with a loop by page templates.

```
{ '${indexName}': index }
```

though it seems like we should be able to. Instead, we create an array containing the string we want. Since JavaScript automatically converts arrays to strings by concatenating their elements when it needs to, our expression is a quick way to get the same effect as:

```
const temp = {}
temp[indexName] = index
expander.env.push(temp)
```

Those three lines are much easier to understand, though, so we should probably have been less clever.

# 9.6 How did we know how to do all of this?

We have just implemented a simple programming language. It can't do arithmetic, but if we wanted to add tags like:

```
<span z-math="*"><span z-var="width"/></span z-num="1"/>
```

we could. It's unlikely anyone would use the result—typing all of that is so much clumsier than typing `width+1` that people wouldn't use it unless they had no other choice—but the basic design is there.

We didn't invent any of this from scratch, any more than we invented the parsing algorithm of Chapter 8. Instead, we did what you are doing now: we read what other programmers had written and tried to make sense of the key ideas.

The problem is that “making sense” depends on who we are. When we use a low-level language, we incur the cognitive load of assembling micro-steps into something more meaningful. When we use a high-level language, on the other hand, we incur a similar load translating functions of functions (of functions...) or meta-classes templated on object factories) into actual operations on actual data.

More experienced programmers are more capable at both ends of the curve, but that's not the only thing that changes. If a novice's comprehension curve looks like the lower curve in Figure 9.10, then an expert's looks like the upper one. Experts don't just understand more at all levels of abstraction; their preferred level has also shifted so that $\sqrt{x^2 + y^2}$ is actually more readable than the medieval expression “the side of the square whose area is the sum of the areas of the two squares whose sides are given by the first part and the second part”.