```
In [24]: number_of_y_in_python = 'Python'.count('y')

In [25]: number_of_y_in_python
Out[25]: 1
```

In this case, the count() method returned the value 1, which was then stored in the variable.

# Chained Assignment and Internment

You can simultaneously assign the same value to multiple variables using a chained assignment:

```
In [26]: answer_to_life = answer_to_the_universe = answer_to_everything = 42
```

Interestingly, Python doesn't create a new object for each of these variables; they all have the same identity:

```
In [27]: id(answer_to_life)
Out[27]: 140718644390624

In [28]: id(answer_to_the_universe)
Out[28]: 140718644390624

In [29]: id(answer_to_everything)
Out[29]: 140718644390624
```

To improve processing speed, Python creates a small cache of memory addresses at startup. It uses some of these for a list of small integer values (-5 to 256). The programming practice of using references in place of copies of equal objects is called interning. Larger values not in the cache will get new addresses. For example:

```
In [30]: big_var1 = 5**9

In [31]: big_var2 = 5**9

In [32]: id(big_var1)
Out[32]: 2642973757040

In [33]: id(big_var2)
Out[33]: 2642973756016
```

Some strings are also interned by Python as an optimization. As Python code is compiled, identifiers such as variable names, function names, and class names are interned. Other strings may be interned, as well. Python automatically makes this determination on a code-by-code basis.

An advantage of string interning is that when you're comparing two variables Python can compare memory addresses. This is faster than comparing each string character by character.