# # 19 Built-in variables

In chapter 16, we saw that the symbol @_ is a special “built-in variable”: whenever our program calls a user-defined function, say the function despace() which we defined in that chapter, @_ stands for the list of arguments it is called with. Our program might say:

```
$stringA = "a string of letters";
print (despace ($stringA), "\n");
a_string_of_letters
```

- in this case, while the code headed sub despace is being interpreted by the machine, the symbol @_ (which is used within that code) stands for the one-element array whose single element is $stringA.

Perl has numerous built-in variables – a few others are also arrays, most are scalars. Let’s look at some of the most useful of them.

![](bbox=[0.11, 0.5, 0.93, 0.89])