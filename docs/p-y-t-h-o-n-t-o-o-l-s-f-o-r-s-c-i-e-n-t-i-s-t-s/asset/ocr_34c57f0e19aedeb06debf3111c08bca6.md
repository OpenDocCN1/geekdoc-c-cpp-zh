They're the same object. So, if you alter one, you alter the other:

```
In [113]: my_patroni[0] = 'stag'
```

```
In [114]: my_patroni
Out[114]: ['stag', 'hare', 'doe']

In [115]: your_patroni
Out[115]: ['stag', 'hare', 'doe']
```

Changing the first item in my_patroni changed the same item in your _patroni. This kind of behavior can keep you up bug-hunting all night.

To properly copy a mutable object, like a list, use the copy() method:

```
In [116]: my_patroni = ['cat', 'hare', 'doe']
```

```
In [117]: your_patroni = my_patroni.copy()
```

```
In [118]: your_patroni
Out[118]: ['cat', 'hare', 'doe']
```

Alternatively, you can use slice notation to copy the whole list from start to finish:

```
In [119]: your_patroni = my_patroni[:]
```

Regardless of the method, each list object has a separate identity:

```
In [120]: id(my_patroni), id(your_patroni)
Out[120]: (281240443968, 281240620288)
```

That's great, but we're not through yet. The slice and copy() methods make a _shallow copy_. This means that if a list contains nested lists, copy() duplicates only references to the inner, nested lists. Let's look at an example:

```
In [121]: my_patroni = [['cat', 'hare'], ['doe', 'stag']]
```

```
In [122]: your_patroni = my_patroni.copy()
```

```
In [123]: id(my_patroni), id(your_patroni)
Out[123]: (281240513024, 281240710976)
```

As expected, these two lists have different identities, meaning that they're different objects. Now let's check the identity of the first nested list, at index 0:

```
In [124]: id(my_patroni[0]), id(your_patroni[0])
Out[124]: (281240520640, 281240520640)
```