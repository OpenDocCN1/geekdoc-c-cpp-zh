```
python
1
2
3
ok
...
```

# 4.1.7 cPickle

A faster version of pickle is 'cPickle' which is a 'C' compiled version of pickle. This can be easily imported as follows:

```
import cPickle as pickle
```

Here is an example its essentially the same but while using idle you get a different effect using 'test1' or 'print test1':

```
>>>import cPickle as pickle
>>>
>>> test1 = ('I love python', 1, [1, 2, 3] )
>>> test1
('I love python', 1, [1, 2, 3])
>>>
>>> part1 = pickle.dumps(test1)
>>> part1
"(S'I love python'\np1\n(lp1\nI1\naS'2'\naI3\na\ntp2\n."
>>>
>>> print part1
(S'I love python'
p1
(lp1
I1
aS'2'
aI3
a
tp2
.
>>>
```

# 4.1.8 Python with Statement

Using the 'with' statement cuts down on exception handling for file stream by avoiding the need for 'try/finally' blocks of code. According to python documentation, the 'with' statement clarifies code previously by 'try...finally' blocks to ensure clean-up code is executed. Syntax is as follows: