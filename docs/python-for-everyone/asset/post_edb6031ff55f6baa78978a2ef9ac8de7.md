
The super/sub terminology comes from set theory. Look at the set of all questions. Not all of them are ChoiceQuestion objects; some of them are other kinds of questions. Therefore, the set of ChoiceQuestion objects is a subset of the set of all question objects, and the set of Question objects is a superset of the set of ChoiceQuestion objects. The more specialized objects in the subset have a richer state and more capabilities.

## 10.3 Calling the Superclass Constructor

The subclass is responsible for defining its own instance variables.

Consider the process of constructing a subclass object. A subclass constructor can only define the instance variables of the subclass. But the superclass instance variables also need to be defined.

The subclass constructor must explicitly call the superclass constructor.

The superclass is responsible for defining its own instance variables. Because this is done within its constructor, the constructor of the subclass must explicitly call the superclass constructor. To call the superclass constructor, you use the `__init__` special method. But the constructors of both classes have the same name. To distinguish between the constructor of the superclass and that of the subclass, you must use the super function in place of the self reference when calling the constructor:

```
class ChoiceQuestion(Question) :
    def __init__(self) :
        super().__init__()
        self._choices = []
```

Use the super function to call the superclass constructor.

The superclass constructor should be called before the subclass defines its own instance variables. Note that the self reference must still be used to define the instance variables of the subclass.

If a superclass constructor requires arguments, you must provide those as arguments to the `__init__` method. For example, suppose the constructor of the Question superclass accepted an argument for setting the question text. Here is how a subclass constructor would call that superclass constructor:

```
class ChoiceQuestion(Question) :
    def __init__(self, questionText) :
        super().__init__(questionText)
        self._choices = []
```

### Syntax 10.2 Subclass Constructor

```
Syntax
class SubclassName(SuperclassName) :
    def __init__(self, parameterName1, parameterName2, ...) :
        super().__init__(arguments)
        constructor body

class ChoiceQuestion(Question) :
    def __init__(self, questionText) :
        super().__init__(questionText)
        self._choices = []

The super function is used to refer to the superclass.
The subclass constructor body can contain additional statements.
The superclass constructor is called first.
```

As another example, suppose we have defined a vehicle class and the constructor requires an argument:

```
class Vehicle :
    def __init__(self, numberOfTires) :
        self._numberOfTires = numberOfTires
        ...
```

We can extend the Vehicle class by defining a Car subclass:

```
class Car(Vehicle) :
    def __init__(self) :
        # Call the superclass constructor to define its instance variable.
        super().__init__(4)

        # This instance variable is added by the subclass.
        self._plateNumber = "??????"

        ...
```

When a Car object is constructed,

```
aPlainCar = Car()
```

the constructor of the Car subclass calls the constructor of the superclass and passes the value 4 as the argument (because a standard car has four tires). The Vehicle superclass uses that value to initialize its _numberOfTires instance variable. Figure 7 illustrates the steps involved in constructing a Car object.

![](img/750b92790cdabe8df976962ba8bc905d_541_0.png)

Figure 7 Creating an Object of a Subclass

Following are the complete Vehicle and Car classes and a simple test program:

```
ch10/car.py
1 ##
2 # This module defines classes that model vehicle classes.
3 #
4 #
5 # A generic vehicle superclass.
6 #
7 class Vehicle :
8     # Constructs a vehicle object with a given number of tires.
9     # @param numberOfTires the number of tires on the vehicle
10    #
11   def __init__ (self, numberOfTires) :
12       self.__numberOfTires = numberOfTires
13   #
14   #
15   ## Gets the number of tires on the vehicle.
16   #
17   # @return number of tires
18   def getNumberOfTires(self) :
19       return self.__numberOfTires
20   #
21   ## Changes the number of tires on the vehicle.
22   #
23   # @param newValue the number of tires
24   def setNumberOfTires(self, newValue) :
25       self.__numberOfTires = newValue
26   #
27   ## Gets a description of the vehicle.
28   # @return a string containing the description
29   def getDescription(self) :
30       return "A vehicle with " + self.__numberOfTires + " tires"
31   #
32   #
33   #
34   # A specific type of vehicle - car.
35   #
36   class Car(Vehicle) :
37       # Constructs a car object.
38       #
39       def __init__ (self) :
40           # Call the superclass constructor to define its instance variables.
41           super().__init__(4)
42       #
43       # This instance variable is added by the subclass.
44       self.__plateNumber = "???????"
45       #
46       ## Sets the license plate number of the car.
47       # @param newValue a string containing the number
48       #
49       def setLicensePlateNumber(self, newValue) :
50           self.__plateNumber = newValue
51       #
52       ## Gets a description of the car.
53       # @return a string containing the description
54       def getDescription(self) :
55           return "A car with license plate " + self.__plateNumber
```

```
##
# This program provides a simple test of the Car class.
#
#
from car import Car

def main():
    aPlainCar = Car()
    printInfo(aPlainCar)

    alimo = Car()
    alimo.setLicensePlateNumber("W00HO0")
    alimo.setNumberOfTires(8)
    printInfo(alimo)

def printInfo(car):
    print(car.getDescription())
    print("Tires:", car.getNumberOfTires())

# Start the program
main()
```

### Program Run

```
A car with license plate ?????
Tires: 4
A car with license plate W00HO0
Tires: 8
```

![](img/750b92790cdabe8df976962ba8bc905d_543_0.png)

- 11. Suppose the class Employee is defined as follows:

  class Employee :
      def __init__(self) :
          self._name = ""
          self._baseSalary = 0.0
      def setName(self, newName) :
      def setBaseSalary(self, newSalary) :
      def getName(self) :
      def getSalary(self) :
      ...

- 12. Define a constructor for the Manager class that accepts the base salary as an argument and sets the instance variable appropriately.

- 13. What instance variables does an object of the Manager class in Self Check 11 have?

- 14. Suppose we define the class Limousine as a subclass of the Car class:

  class Limousine(Car) :
      def __init__(self) :
          super().__init__()
          self.setNumberOfTires(8)

  Draw a diagram that shows the class hierarchy of the Limousine class.

- 15. What instance variables does an object of the Limousine class contain?

## 10.4 Overriding Methods

> An overriding method can extend or replace the functionality of the superclass method.

The subclass inherits the methods in the superclass. If you are not satisfied with the behavior of an inherited method, you **override** it by specifying a new implementation in the subclass.

![](img/750b92790cdabe8df976962ba8bc905d_544_0.png)

Should you extend a house or replace it? You face the same question when overriding a superclass method. In other cases, a subclass method replaces the functionality of a superclass method, implementing an entirely different behavior.

Consider the `display` method of the `ChoiceQuestion` class. It overrides the superclass `display` method in order to show the choices for the answer. This method **extends** the functionality of the superclass version. This means that the subclass method carries out the action of the superclass method (in our case, displaying the question text), and it also does some additional work (in our case, displaying the choices). In other cases, a subclass method replaces the functionality of a superclass method, implementing an entirely different behavior.

Let us turn to the implementation of the `display` method of the `ChoiceQuestion` class. The method needs to:

- **Display the question text.**
- **Display the answer choices.**

The second part is easy because the answer choices are an instance variable of the subclass.

```
class ChoiceQuestion(Question) :
    ...
    def display(self) :
        # Display the question text.
        ...
        # Display the answer choices.
        for i in range(len(self._choices)) :
            choiceNumber = i + 1
            print("%d: %s" % (choiceNumber, self._choices[i]))
```

But how do you get the question text? You can't access the `text` variable of the superclass directly because it is private.

Instead, you can call the private method of the superclass, using the `super` function:

> Use the `super` function to call a superclass method.

```
def display(self) :
    # Display the question text.
    super().display() # OK
    # Display the answer choices.
    ...
```

If you use the `self` reference instead of the `super` function, then the method will not work as intended.

```
def display(self) :
    # Display the question text.
    self.display() # Error--invokes display() of ChoiceQuestion.
    ...
```
