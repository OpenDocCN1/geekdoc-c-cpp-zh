In a larger application, the **form** for submitting articles would probably become its own component. However, having the form be its own component makes the data passing more complex, so we're going to simplify in this chapter and have only two components.

For now two components will work fine, but we'll learn how to deal with more sophisticated data architectures in later chapters of this book.

But first thing's first, let's generate a new application by running the same `ng new` command we ran before to create a new application passing it the name of the app we want to create (here, we'll create an application called angular-reddit):

```
1 ng new angular-reddit
```

We've provided a completed version of our `angular-reddit` in the example code download. If you ever need more context, be sure to check it out to see how everything fits together.

# Adding CSS

First thing we want to do is add some CSS styling so that our app isn't completely unstyled.