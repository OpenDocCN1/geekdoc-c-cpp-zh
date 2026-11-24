# # CHAPTER 10 Strings

# ## Chapter Objectives

In this chapter we will learn the following:

+   - String–an array of characters
+   - Use of scanf() and printf() with strings
+   - gets and puts
+   - String copy
+   - Finding string length
+   - Library functions for string handling

We studied arrays in Chapter 8. We know that arrays are user-defined data types containing same data type such as integers or real numbers. We also discussed one-dimensional and multi-dimensional arrays. We know how to address each element. In C language, string is a special type of array. When a data item, constant or variable consists of array of characters, such arrays are known as strings. We will study more operations using strings in this chapter.

# ## STRING—AN ARRAY OF CHARACTERS

As we know char is a basic data type. A string is formed using an array of the basic data type char. We can define a string variable as well as string literal. String literals are words surrounded by double quotation marks. In reality, both of these string types are collections of characters stored contiguously, i.e., next to each other in the memory. The only difference is that we cannot modify string literals, whereas we can modify string variables. We can define a single character by enclosing it within single quotes as given below.

```
char ch = 's';
```

The above declares a ch of type char and initializes with a character constant s.