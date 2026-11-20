# # Chapter 2: Using Arrays

# ## In This Chapter

+   - Working with basic one-dimensional arrays
+   - Using array initializers to set the initial values of an array
+   - Using for loops with arrays
+   - Working with two-dimensional arrays
+   - Working with the Arrays class

> > could use a rise... ...
> Oh, arrays. Sorry.

Arrays are an important aspect of any programming language, and Java is no exception. In this chapter, you discover just about everything you need to know about using arrays. I cover run-of-the-mill one-dimensional arrays; multidimensional arrays; and two classes that are used to work with arrays, named `Array` and `Arrays`.

# ## Understanding Arrays

An `array` is a set of variables that is referenced by using a single variable name combined with an index number. Each item of an array is called an `element`. All the elements in an array must be of the same type. Thus the array itself has a type that specifies what kind of elements it can contain. An `int` array can contain `int` values, for example, and a `String` array can contain strings.

The index number is written after the variable name and enclosed in brackets. So if the variable name is `x`, you could access a specific element with an expression like `x[5]`.

> > **TIP** You might think that `x[5]` would refer to the fifth element in the array. But index numbers start with zero for the first element, so `x [5]` actually refers to the sixth element. This little detail is one of the chief causes of problems when working with arrays — especially if you cut your array-programming teeth in a language in which arrays are indexed from one instead of from zero. So, in Java, get used to counting from zero instead of from one.