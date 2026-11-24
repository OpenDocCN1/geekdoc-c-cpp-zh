# Special Topic 10.1

# The Cosmic Superclass: object

In Python, every class that is declared without an explicit superclass automatically extends the class object. That is, the class is the direct or indirect superclass of every class in Python (see Figure 4). The object class defines several very general methods, including the __repr__ method.

The __repr__ method returns a string representation for each object. By default, this includes the name of the class from which the object was created and the name of the module in which the class was defined. For example, we can create two Question objects and print the string representation of each:

```
first = Question()
second = Question()
print(repr(first))
print(repr(second))
```

which results in the output

```
<questions.Question object at 0xb7498d0c>
<questions.Question object at 0xb7498d0c>
```

As you learned in Section 9.11, the __repr__ method can be overridden in a user-defined class to provide a more meaningful representation of the object. For example, in the Fraction class, we defined the __repr__ method to return the string representation of a rational number in the form #/#.

The __repr__ method is often overridden in subclasses for use in debugging. For example, we can override the __repr__ method in the Question class to return both the question and correct answer:

```
class Question :
    ...
    def __repr__(self) :
        return "Question[%s, %s]" % (self._text, self._answer)
```

When testing implementation of the Question class, we can create test objects and print them to verify that they contain the correct data:

```
q = Question()
print("Created object:", q)
```

![](bbox=[0.18, 0.63, 0.9, 0.9])

Figure 4 The object Class is a Superclass of Every Python Class