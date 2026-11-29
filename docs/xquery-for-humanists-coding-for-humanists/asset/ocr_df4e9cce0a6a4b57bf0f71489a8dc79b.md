This expression provides us with the right answers: "0300137230" and "9780300137231". We no longer have that extra hyphen character in the result for our second identifier. Now how do we plug the results in to the fn:string-length() function to get our character counts?

Here we need to pause and consider an important characteristic about functions in XQuery. Functions are composable. This means that we can take the results of one function and pass them to another function. We just need to make sure that the output of the first function matches the input type of the next function. Looking back at the signature for fn:replace(), we see that it returns a string. The signature of the fn:string-length() function indicates that it takes a string as its argument. We have a match! Now let's just put them together:

```
/book/identifier/fn:string-length(fn:replace(., "-", ""))
```

This expression gives us the correct answers: "10" and "13". Things might look a little complicated, though. The trick to reading nested or composed functions is that you need to read things backward—that is, from right to left, and inside to outside at each step. In other words, in the XPath expression above, the fn:replace() function inside the parenthesis will be evaluated first. Next, the fn:string-length() function will be evaluated. In theory, it's possible to chain an infinite number of functions together. In practice, you'll probably want to limit yourself to composing two or three functions; it's easy to get lost in a sea of parentheses. As we move into our chapters on XQuery, we'll show you alternative ways of composing functions so that they are clearer and easier to read.

# 4.5 XPath Tips and Tricks

We'll wrap up this chapter by indicating a few tips and tricks for writing effective and practical XPath expressions.

# 4.5.1 Wildcards

As we mentioned in the previous chapter, a common XML "gotcha" arises from forgetting that nodes belong to a particular XML namespace. If you