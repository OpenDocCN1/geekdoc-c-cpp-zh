
- The first band is the first significant digit of the resistance value.
- The second band is the second significant digit of the resistance value.
- The third band is the decimal multiplier.
- The fourth band indicates the tolerance.

![](img/750b92790cdabe8df976962ba8bc905d_526_0.png)

| Color | Digit | Multiplier | Tolerance |
| :--- | :--- | :--- | :--- |
| Black | 0 | ×10⁰ | — |
| Brown | 1 | ×10¹ | ±1% |
| Red | 2 | ×10² | ±2% |
| Orange | 3 | ×10³ | — |
| Yellow | 4 | ×10⁴ | — |
| Green | 5 | ×10⁵ | ±0.5% |
| Blue | 6 | ×10⁶ | ±0.25% |
| Violet | 7 | ×10⁷ | ±0.1% |
| Gray | 8 | ×10⁸ | ±0.05% |
| White | 9 | ×10⁹ | — |
| Gold | — | ×10⁻¹ | ±5% |
| Silver | — | ×10⁻² | ±10% |
| None | — | — | ±20% |

For example (using the values from the table as a key), a resistor with red, violet, green, and gold bands (left to right) will have 2 as the first digit, 7 as the second digit, a multiplier of 10⁵, and a tolerance of ±5 percent, for a resistance of 2,700 kΩ, plus or minus 5 percent.

## Science P9.31

The figure below shows a frequently used electric circuit called a “voltage divider”. The input to the circuit is the voltage vᵢ; The output is the voltage vₒ. The output of a voltage divider is proportional to the input, and the constant of proportionality is called the “gain” of the circuit. The voltage divider is represented by the equation

```
G = vₒ / vᵢ = R₂ / (R₁ + R₂)
```

where G is the gain and R₁ and R₂ are the resistances of the two resistors that comprise the voltage divider.

![](img/750b92790cdabe8df976962ba8bc905d_526_1.png)

Manufacturing variations cause the actual resistance values to deviate from the nominal values, as described in Exercise P9.29. In turn, variations in the resistance values cause variations in the values of the voltage divider. We calculate the nominal value of the gain using the nominal resistance values and the actual value of the gain using actual resistance values.

Write a program that contains two classes, VoltageDivider and Resistor. The Resistor class is described in Exercise P9.29. The VoltageDivider class should have two instance variables that are objects of the Resistor class. Provide a single constructor that accepts two resistor objects, nominal values for their resistances, and the resistor tolerance. The class should provide public methods to get the nominal and actual values of the voltage divider's gain.

Write a driver program that demonstrates that the class works properly by displaying nominal and actual gain for ten voltage dividers each consisting of 5% resistors having nominal values R1 = 250 Ω and R2 = 750 Ω.

## ANSWERS TO SELF-CHECK QUESTIONS

- 1. No—the object "Hello, World" belongs to the str class, and the str class has no print method.

- 2. Through the [] operator.

- 3. As a list containing char values.

- 4. None. The methods will have the same effect, and your code could not have manipulated str objects in any other way.

- 5. The _value instance variable wouldn't be defined, and the click method would raise an exception when trying to retrieve its value.

- 6. ```
  def getValue(self) :
      return len(self._strokes)
  ```

- 7. None—the public interface has not changed.

- 8. You cannot access the instance variables directly. You must use the methods provided by the Clock class.

- 9. 2 by 1.90

- 10. There is no method named getAmountDue.

- 11. ```
  # Gets the dollar amount of the current sale.
  # @return the number of dollars
  #
  def getDollars(self) :
  ```

- 12. upper, isdigit. In fact, all methods of the str class are accessors.

- 13. A mutator. Getting the next line from the file removes it from the input, thereby modifying it. Not convinced? Consider what happens if you call the readline method twice. You will usually get two different numbers. But if you call an accessor twice on an object (without a mutation between the two calls), you are sure to get the same result.

- 14. An accessor

- 15. The code tries to directly access an instance variable.

- 16. ```
  (1).hours = 1 # Between 1 and 12
      _minutes = 0 # Between 0 and 59
      _pm = False # True for p.m., False for a.m.
  
      (2).hours = 1 # Between 1 and 23
      _minutes = 0 # Between 0 and 59
  
      (3).totalMinutes = 0 # Between 0 and 60 x 24 - 1
  ```

- 17. They need not change their programs at all because the public interface has not changed.

- 18. ```
  (1).letterGrade # "A+", "B"
      (2).numberGrade # 4.3, 3.0
  ```

- 19. ```
  def __init__(self) :
      self._value = 0
  ```

- 20. "Morgan, Harry"

- 21. ```
  def __init__(self) :
      self._name = "unknown"
  ```

- 22. The objects created from the class will contain no instance variables.

```
def __init__(self):
    self._price = 0.0
    self._description = ""
```

```
def __init__(self, descp = "", price = 0.0):
    self._price = price
    self._description = descp
```

2 1.85 11.90

```
def getDollars(self):
    return int(self._totalPrice)
```

```
def giveChange(self, payment):
    change = payment - self._total
    self.reset()
    return change
```

Add these lines:
register1.clear()
print(register1.getCount())
print("Expected: 0")
print("%.2f", register1.getTotal())
print("Expected: 0.00")

One.

When you make a change to the CashRegister class, it is faster to run the tester program again than it would be to type the testing commands into the interpreter.

Car myCar
Car(wpg)
addGas(amount)
drive(distance)
getGasLeft

front

| gasLeft | milesPerGallon |
| --- | --- |
| 0 | 25 |

back

| gasLeft | milesPerGallon |
| --- | --- |
| -0 | 25 |
| 20 | |
| -16 | |
| -8 | |
| 19 | |

| gasLeft | milesPerGallon | totalMiles |
| --- | --- | --- |
| 0 | 25 | 0 |

| gasLeft | milesPerGallon | totalMiles |
| --- | --- | --- |
| 0 | 25 | 0 |
| 20 | | 100 |
| -16 | | 900 |
| -8 | | |
| 13 | | |

It needs to be incremented in the deposit and withdraw methods. There also needs to be some method to reset it after the end of a statement period.

The instance variable is supposed to be private and not accessible to class users.

Add a list prices. In the addItem method, add the current price to the list. In the clear method, replace the list with an empty one. Also supply a method printReceipt that prints the prices.

The tax ID of an employee does not change, and no setter method should be supplied. The salary of an employee can change, and both getter and setter methods should be supplied.

It is an example of the “state pattern” described in Section 9.9.5. The direction is a state that changes when the bug turns, and it affects how the bug moves.

Both greeting and greeting2 refer to the same string “Hello”.

They both still refer to the string “hello”. The upper method computes the string “HELLO”, but it is not a mutator—the original string is unchanged.

(a) 0
(b) An AttributeError exception is raised.

Two objects are constructed in the calls makeCounter(3) and makeCounter(10). The first object is alive from the call to the constructor until the third line of main, when it is no longer referenced. The second one is alive until the end of the program.

```
44. def __abs__(self) :
```

```
45. class Counter :
    def __repr__(self) :
        return str(self._value)
```

46. Change the default arguments to the constructor of the Fraction class:

```
def __init__(self, numerator = 1,
        denominator = 1) :
```

47. Yes. They would become mutable because these methods would change the values stored in the numerator and denominator instance variables.

48. There are restrictions on how positive and negative values can be stored. In addition, the rational number must be stored in smallest reduced form. If these methods were added, these requirements would have to be enforced.

## CHAPTER 10 INHERITANCE

![](img/750b92790cdabe8df976962ba8bc905d_530_0.png)

### CHAPTER GOALS

- To learn about inheritance
- To implement subclasses that inherit and override superclass methods
- To understand the concept of polymorphism

### CHAPTER CONTENTS

- **10.1 INHERITANCE HIERARCHIES** 508
- Programming Tip 10.1: Use a Single Class for Variation in Values; Inheritance for Variation in Behavior 511
- Special Topic 10.1: The Cosmic Superclass: object 512
- **10.2 IMPLEMENTING SUBCLASSES** 513
- Syntax Tip 10.1: Subclass Definition 514
- Common Error 10.1: Confusing Super- and Subclasses 516
- **10.3 CALLING THE SUPERCLASS CONSTRUCTOR** 517
- Syntax Tip 10.2: Subclass Constructor 517
- **10.4 OVERRIDING METHODS** 521
- Common Error 10.2: Forgetting to Use the super Function When Invoking a Superclass Method 524
- **10.5 POLYMORPHISM** 524
- Special Topic 10.2: Subclasses and Instances 528
- Special Topic 10.3: Dynamic Method Lookup 528
- Special Topic 10.4: Abstract Classes 529
- Common Error 10.3: Don’t Use Type Tests 530
- How To 10.1: Developing an Inheritance Hierarchy 530
- Worked Example 10.1: Implementing an Employee Hierarchy for Payroll Processing 535
- **10.6 APPLICATION: A GEOMETRIC SHAPE CLASS HIERARCHY** 538
