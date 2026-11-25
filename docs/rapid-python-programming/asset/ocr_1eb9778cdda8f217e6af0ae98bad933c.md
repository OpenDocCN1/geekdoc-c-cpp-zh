Plenty of examples have been listed above. At the very least, the base exception class 'Exception(Base Exception)' should be utilized as a default solution for handling multiple cases. Try it with a letter, number, or no data, and 'ctrl-z'.

```
```python
try:
    x=int(raw_input("Enter a number: "))
exception Exception, e:
    print e
```
```

# ### 5.1.4 Ignore Exception

Add 'pass' which is a null operation.

```
```python
try:
    x=int(raw_input("Enter a number: "))
exception Exception, e:
    pass
```
```

# ### 5.1.5 Summary

Make every effort to master exception handling because it will save you when troubleshooting code and more than likely improve the quality of your software development. No exercises are required in this section because you should continue the practice of implementing exception handling moving forward.

# # 6 OOP

# ## 6.1 Object Oriented Programming

# ### 6.1.1 Intro

So far you have been creating programs in a procedural way using functions and blocks of statements. With a slight twist you can wrap your functions into an object, and advance to understanding the concept of the object oriented programming paradigm. Without realizing it, you have already been using certain aspects of object oriented programming but in a procedural way.