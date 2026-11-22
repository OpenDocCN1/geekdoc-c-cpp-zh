The sort() method also comes with a second optional argument for reversing the order of items in the list:

```
In [104]: letters_mixed.case_sort(reverse=True)

In [105]: letters_mixed_case
Out[105]: ['d', 'c', 'a', 'c', 'B']
```

You can pass sort() a sort key to let it know what parameter you want to sort by. In this example, we're sorting based on the length of strings using the len sort key:

```
In [106]: my_list = ['longest' , 'long' , 'longer']

In [107]: my_list.sort(key=len)

In [108]: my_list
Out[108]: ['long' , 'longer' , 'longest']
```

You can even write and pass sort() a custom function to do more complicated sorting. To find out more, visit the sorting tutorial at https://docs.python.org/3/howto/sorting.html.

# The Curious Case of Copy

The act of copying a list reveals perhaps the greatest "gotcha" in the Python language. Pour yourself a cup of coffee, because this may be the most important thing you learn all day.

Remember that variable names are references to an object, but not the object itself! Likewise, when you copy an object using an assignment statement, you copy only the reference to that object. When this behavior is combined with mutable objects, mayhem can result.

Let's assign a list to another list, a seemingly straightforward thing to do:

```
In [109]: my_patroni = ['cat' , 'hare' , 'doe']

In [110]: your_patroni = my_patroni

In [111]: your_patroni
Out[111]: ['cat' , 'hare' , 'doe']
```

You might think my_patroni and your_patroni are separate lists containing identical values, but they're not. Each name points to the same object in memory. You can confirm this by checking the identity of each:

```
In [112]: id(my_patroni), id(your_patroni)
Out[112]: (2181240760640, 2181240760640)
```