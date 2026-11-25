```
```python
uncovered=100-(float(parking)/people*100)
rooms=10*2
freerooms=rooms-people
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```
```

# ### 7.2.1 Convert to OOP using pass

Create the class called complex. Next, call the method object with 'myCo', and rename initial variables with 'myCo.var' etc... Notice which variables are not called.

```
```python
#apartment1.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    pass
myCo=complex()
myCo.unit=10
myCo.parking=8
myCo.pool=1
myCo.rooms=20
myCo.people=15
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freerooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % myCo.rooms
print "We have %g free rooms left" % freerooms
```
```

# ### 7.2.2 Initialize method of conversion

Create the method '__init__' and add the arguments. Next copy and paste the original variables in to the '__init__' method block, then remove 'MyCo' and add self, to each variable. Remove the unit value, add the argument name and lastly comment out the original variables.

```
```python
#apartment2.py
# required information:10 units with 2 bedrooms,
```
```