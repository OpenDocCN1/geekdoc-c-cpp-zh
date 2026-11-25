apartment complex with the following:

+   - 10 units with 2 bedrooms
+   - 8 covered parking slots
+   - 1 pool
+   - x rooms
+   - 15 people

# Calculations:

```
```
rooms=10*2
capacity of filled rooms
uncovered parking
```
```

The idea is to start creating the variables first, then begin creating the calculations.

```
```
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=people/rooms
uncovered=100-(parking/people*100)
rooms=10*2
freerooms=rooms-people
```
```

Now that we have all of our variables in place, we need to print them out.

```
```
print "The complex is at %g" % capacity.
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```
```

Create script below:

```
```
#apartment.py
# required information:10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
unit=10
parking=8
pool=1
rooms=20
people=15
capacity=float(people)/rooms
```
```