Example below:

```
```python
#!/usr/bin/python
#fileset.py
f = open("dat.txt", "wb")
print "Name the file: ", f.name
print "Closed or open: ", f.closed
print "mode: ", f.mode
print "Softspace: ", f.softspace
```
```

Also note you did not need 'dat.txt' to run this script.

> > *Results:*
> > Name the file: dat.txt
> > Closed or open: False
> > mode: wb
> > Softspace: 0

# 4.1.9 Deep Binary Manipulation

Python has a limitation when working with binary files. The smallest unit you can work with is a byte. This can prove challenging when working with a data stream. Working with binary is beyond scope in this book and requires a firm foundation in computer software

But you can use bitwise operators to evaluate if a value is True or False. For example:

```
```python
>>> x=3
>>> x&1!=0
True
>>> x&2!=0
True
>>> x&3!=0
True
>>> x&4!=0
False
```
```

# 4.1.9.1 bit string manipulation

This example converts string to binary using base2

```
```python
>>>print int('001101',2)
13
>>>print int('0000011001',2)
25
```
```