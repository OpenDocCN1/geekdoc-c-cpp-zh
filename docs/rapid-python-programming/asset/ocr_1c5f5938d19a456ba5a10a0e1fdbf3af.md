```
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
        self.rooms=rooms
        self.people=people
myCo=complex(10,8,1,20,15)
#myCo.unit=10
#myCo.parking=8
#myCo.pool=1
#myCo.rooms=20
#myCo.people=15
#comment out the next two blocks
capacity=float(myCo.people)/myCo.rooms
uncovered=100-(float(myCo.parking)/myCo.people*100)
myCo.rooms=10*2
freeRooms=myCo.rooms-myCo.people
print "The complex is at %g capacity" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" %myCo.rooms
print "We have %g free rooms left "%freeRooms
```

# 7.2.3 Last part conversion

Please note that you are commenting out large blocks of code to be converted over as you work. Next, create a method to calculate your values and a method to print out your values. Then rename each variable to 'self.name' notation and initialize 'calc' method and the 'print' method.

```
#apartment3.py
# required information: 10 units with 2 bedrooms,
#8 covered parking
#1 pool, x rooms, 15 people
class complex:
    def __init__(self, unit, parking, pool, rooms, people):
        self.unit=unit
        self.parking=parking
        self.pool=pool
```