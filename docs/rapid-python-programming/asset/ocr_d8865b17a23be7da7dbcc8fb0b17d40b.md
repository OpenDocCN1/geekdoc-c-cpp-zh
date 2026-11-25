```
```
print "I have", len(mylist), 'items in mylist'
print "I am adding ink to mylist"
mylist.append('ink')
print "mylist append: ",mylist
mylist.sort()
print "mylist sorted: ",mylist
print "first item in mylist: ",mylist[0]
print "second item in mylist: ",mylist[1]
del mylist[1]
print "removed second item in mylist: ",mylist
```
```

# ### 3.2.2 help(tuple)

Tuples are similar to lists except they are immutable like strings. You would use them when you are sure that they will not change.

```
```
#mytuple.py
mytuple = ('pen', 'pencils', 'paper')
print 'mytuple contains: ',mytuple
print 'I have',len(mytuple), 'in mytuple'
drawer = ('ruler', 'paperclips', mytuple)
print 'mytuple and drawer contain: ',drawer
print 'first item in first tuple is : ',drawer[2][0]
```
```

# ### 3.2.3 Tuple in Print Statement

The following attributes “%s” for string “%d” for integer, and “%f” float which defaults to 6 decimal places.

```
```
#tupleprint.py
book = "Wheel of Time Dragon Reborn"
cost = 45.9
print 'This %s book is %d' % (book, cost)
print 'This %s book is %f' % (book, cost)
print 'This %s book is %6.4f' % (book, cost)
print 'This %s book is %6.2f' % (book, cost)
```
```

# ### 3.2.4 Dictionary

help('dict')

A dictionary is like an address book. This example will use an inventory system.

```
```
#inventory.py
inv = {'monitors': 'two', 'printers': 5, 'keyboards':3}
```
```