
### 7.1.3 Assert

Assert is commonly used in debugging code. The format for assert is (assert <test>, <message>). For example.

```python
#assert.py
blah=int(raw_input("enter number greater than 3: "))
assert blah !=3, 'strange why did you enter 3'
```

Results:

```
enter number greater than 3: 3
Traceback (most recent call last):
 File "assert.py", line 9, in <module>
 assert blah !=3, 'strange why did you enter 3'
AssertionError: strange why did you enter 3
```

The statement asserts that something is true. If you enter '3', an error would be raised and the assert message will be passed at standard output. If you have a list such as:

```python
list=['hello']
assert len(list) >= 1
```

The assertion is true and no message is passed. You might need an assertion to enforce that something is in a list, because you may have designed your program to operate with at least one item in the list. If that list is empty, you want your program to exit out with an assert message that stipulates why the program exited.

### 7.1.4 eval

'Eval' is another example of a function that evaluates a string. The program below will also demonstrate the lack of trust from which you receive the string from your source.

```python
#aaeval.py
a='a'
blah=raw_input("enter numbers: ")
print blah
print "my eval is: " eval(blah)
print "my type is: " type(blah)
```

Test this program 8 different times with the following sources: (3, 2.5, a, b, 'b', 2*3, '2*3', "len('hello')")

### 7.1.5 exec

This is executed dynamically at run time. Depending on your objective, it can be very useful to mix python with bash or another scripting language.

```python
>>> exec 'print "hello"'
```

Here is a more practical example:

```python
#exec.py
code = """
def foo(x): return x+1
print 'hello world.'
"""
exec code
print foo(3)
```

Results:

hello world.
4

### 7.1.6 repr

'Repr' simply displays a printable representation of the object. For example:

```python
#rep.py
i=[]
i.append('blah')
print repr(i)
```

This is useful if you are in the middle of coding and simply forgot what a variable might be and need to return a printable representation of the object. You can control the level if '__repr__' is defined.

### 7.1.7 switch or case

Python does not have a switch statement also known as a case statement like many of the other programming languages. Blogs from a search engine will reveal as much. It was not designed for that need. The elegance of a properly used if/else statement provides additional tests as well as equality checks and a default response. Using a dictionary doesn't have those features and you might find yourself throwing an exception more than once. This is a choice that can lead to creative code inspiring you to strive for improvements. A typical 'C' statement below would be as follows: Do not type out example code below.

```c
switch(num){
        case val1: /* code for val1 */
        break;
        case val2: /* code for val2 */
        break;
        default: /* default code nothing chosen */
        break;
}
```

Here is a practical example in bash that you can test if you do not have 'C' installed or knowledge of 'C'.

```bash
function case1(){
echo "print case1 statement"
}
function case2(){
echo "print case2 statement"
}
function case3(){
echo "print case3 statement"
}
function case4(){
echo "print case4 statement"
}
echo "1) case1"
echo "2) case2"
echo "3) case3"
echo "3) case4"
echo -e "enter number 1-4: "
read blah
case $blah in
1) case1
;;
2) case2
;;
3) case3
;;
4) case4
esac
```

Here is an example of a case or switch statement created using a dictionary:

```python
#case.py
print "0: exit"
print "1: sqr 4"
print "2: list 1-10"
print "3: print even list 1-10"
data=int(raw_input("Enter 0-3: "))
x=4
def exit():
    print "you exited"
def sqr():
    print x*x
def list():
    for x in range(10):
        print x
def even():
    for x in range(1,10):
        if x % 2 == 0:
            print x
blah={0: exit, 1: sqr, 2: list, 3: even }
blah[data]()
```

This can be re-written using lambda but you run into an additional limitation such as the inability to print statements. It is not recommended to pass arguments to a lambda function while choosing an item in the dictionary to run at the same time. It defeats the purpose of the switch. The idea is to write code that can be easily understood. Lambda must be an expression not a statement. The if-else is still the best option.

## 7.2 Converting to OOP with pass

Converting your procedural programs to the object oriented programming style can be a fun exercise. Most of the time you simply begin with an idea and want to start writing code immediately. Keep in mind that this approach falls far behind the standard for enterprise application design which would begin using 'OOP' prototyping of new classifications from the start. It is possible that your idea could blossom into something that requires an enterprise level programming paradigm. The examples below retain comments in the code through conversion. For example, let's say you have an apartment complex with the following:

- 10 units with 2 bedrooms
- 8 covered parking slots
- 1 pool
- x rooms
- 15 people

### Calculations:

```
rooms=10*2
capacity of filled rooms
uncovered parking
```

The idea is to start creating the variables first, then begin creating the calculations.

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

Now that we have all of our variables in place, we need to print them out.

```
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

Create script below:

```python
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
uncovered=100-(float(parking)/people*100)
rooms=10*2
freerooms=rooms-people
print "The complex is at %g" % capacity
print "There are %g percent people with uncovered parking" % uncovered
print "We have %g rooms" % rooms
print "We have %g free rooms left" % freerooms
```

### 7.2.1 Convert to OOP using pass

Create the class called complex. Next, call the method object with 'myCo', and rename initial variables with 'myCo.var' etc... Notice which variables are not called.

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

### 7.2.2 Initialize method of conversion

Create the method '__init__' and add the arguments. Next copy and paste the original variables in to the '__init__' method block, then remove 'MyCo' and add self, to each variable. Remove the unit value, add the argument name and lastly comment out the original variables.

```python
#apartment2.py
# required information:10 units with 2 bedrooms,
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

### 7.2.3 Last part conversion

Please note that you are commenting out large blocks of code to be converted over as you work. Next, create a method to calculate your values and a method to print out your values. Then rename each variable to 'self.name' notation and initialize 'calc' method and the 'print' method.

```python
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
