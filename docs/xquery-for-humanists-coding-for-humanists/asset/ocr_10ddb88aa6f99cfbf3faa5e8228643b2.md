benefit in the long run from keeping core functionality in the language you know best.

# 8.5 Higher-Order Functions

As we close out this chapter on functional programming, let’s revisit the concept of a function again. We’ve seen how functions accept and return different types of information as inputs and outputs. We’ve built functions that accept strings and return booleans. We’ve also built functions that accept strings and return elements. But functions can accept and return many more types than strings, booleans, and elements. Among other things, functions can accept and return functions. A higher-order function is a function that either takes a function as an argument or evaluates to a function.

If the concept of a higher-order function sounds complicated, don’t worry! You’ve already seen higher-order functions in practice. When we used a simple map operator to apply a function to all the items in a sequence, we were essentially writing a higher-order function. A fold represents another instance of a higher-order function. Using higher-order functions allows us to write more modular and re-usable code.

In the following example, we’ll explore a higher-order function called fn:filter(). As the name suggests, the function filters out items in a sequence based on any criteria that you provide. We’ll write a filter to screen out English poets who did not live during certain historical time periods. Here’s the list of our poets:

+   Shakespeare (1564–1616)
+   Milton (1608–1674)
+   Dryden (1631–1700)
+   Blake (1757–1827)
+   Keats (1795–1821)

How can we write a function that filters out anyone in this list who did not live during the seventeenth century?

Let’s begin by looking at the signature of the fn:filter() function:

```
fn:filter($seq as item()*, $f as function(item()) as
```