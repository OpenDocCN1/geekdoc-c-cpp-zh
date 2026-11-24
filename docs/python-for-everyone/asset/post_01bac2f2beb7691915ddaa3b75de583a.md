
computing the fee into a separate method that you call from the deposit and withdraw methods.

### Business P10.22
Implement a superclass `Appointment` and subclasses `Onetime`, `Daily`, and `Monthly`. An appointment has a description (for example, “see the dentist”) and a date. Write a method `occursOn(year, month, day)` that checks whether the appointment occurs on that date. For example, for a monthly appointment, you must check whether the day of the month matches. Then fill in list of `Appointment` objects with a mixture of appointments. Have the user enter a date and print out all appointments that occur on that date.

![](img/750b92790cdabe8df976962ba8bc905d_574_0.png)

### Business P10.23
Improve the appointment book program of Exercise P10.22. Give the user the option to add new appointments. The user must specify the type of the appointment, the description, and the date.

### Business P10.24
Improve the appointment book program of Exercise P10.22 and P10.23 by letting the user save the appointment data to a file and reload the data from a file. The saving part is straightforward: Make a method save. Save the type, description, and date to a file. The loading part is not so easy. First determine the type of the appointment to be loaded, create an object of that type, and then call a `load` method to load the data.

### Science P10.25
In this problem, you will model a circuit consisting of an arbitrary configuration of resistors. Provide a superclass `Circuit` with a method `getResistance`. Provide a subclass `Resistor` representing a single resistor. Provide subclasses `Serial` and `Parallel`, each of which contains a list of `Circuit` objects. A `Serial` circuit models a series of circuits, each of which can be a single resistor or another circuit. Similarly, a `Parallel` circuit models a set of circuits in parallel. For example, the following circuit is a `Parallel` circuit containing a single resistor and one `Serial` circuit:

![](img/750b92790cdabe8df976962ba8bc905d_574_1.png)

Use Ohm’s law to compute the combined resistance.

### Science P10.26
Part (a) of the figure on the next page shows a symbolic representation of an electric circuit called an *amplifier*. The input to the amplifier is the voltage $v_i$; and the output is the voltage $v_o$. The output of an amplifier is proportional to the input. The constant of proportionality is called the “gain” of the amplifier. Parts (b), (c), and (d) show schematics of three specific types of amplifier: the *inverting amplifier*, *noninverting amplifier*, and *voltage divider amplifier*. Each of these three amplifiers consists of two resistors and an op amp. The value of the gain of each amplifier depends on the values of its resistances. In particular, the gain, $g$, of the inverting amplifier is given by $g = -\frac{R_2}{R_1}$. Similarly the gains of the noninverting amplifier and voltage divider amplifier are given by \( g = 1 + \frac{R_2}{R_1} \) and \( g = \frac{R_2}{R_1 + R_2} \), respectively.

![](img/750b92790cdabe8df976962ba8bc905d_575_0.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_1.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_2.png)

![](img/750b92790cdabe8df976962ba8bc905d_575_3.png)

Write a Python program that represents the amplifier as a superclass and represents the inverting, noninverting, and voltage divider amplifiers as subclasses. Give the subclass two methods, getGain and getDescription that returns a string identifying the amplifier. Each subclass should have a constructor with two arguments, the resistances of the amplifier.

The subclasses need to override the getGain and getDescription methods of the superclass.

Supply a class that demonstrates that the subclasses all work properly for sample values of the resistances.

Resonant circuits are used to select a signal (e.g., a radio station or TV channel) from among other competing signals. Resonant circuits are characterized by the frequency response shown in the figure below. The resonant frequency response is completely described by three parameters: the resonant frequency, \(\omega_o\), the bandwidth, \(B\), and the gain at the resonant frequency, \(k\).

![](img/750b92790cdabe8df976962ba8bc905d_575_4.png)

Two simple resonant circuits are shown in the figure below. The circuit in (a) is called a parallel resonant circuit. The circuit in (b) is called a series resonant circuit. Both resonant circuits consist of a resistor having resistance R, a capacitor having capacitance C, and an inductor having inductance L.

![](img/750b92790cdabe8df976962ba8bc905d_576_0.png)

These circuits are designed by determining values of R, C, and L that cause the resonant frequency response to be described by specified values of $\omega_0$, B, and k. The design equations for the parallel resonant circuit are:

```
R = k, C = 1/BR, and L = 1/\omega_0^2 C
```

Similarly, the design equations for the series resonant circuit are:

```
R = 1/k, L = R/B, and C = 1/\omega_0^2 L
```

Write a Python program that represents ResonantCircuit as a superclass and represents the SeriesResonantCircuit and ParallelResonantCircuit as subclasses. Give the superclass three instance variables representing the parameters $\omega_0$, B, and k of the resonant frequency response. The superclass should provide public methods to get and set each of these variables. The superclass should also provide a display method that prints a description of the resonant frequency response. Each subclass should provide a method that designs the corresponding resonant circuit. The subclasses should also override the display method of the superclass to print descriptions of both the frequency response (the values of $\omega_0$, B, and k) and the circuit (the values of R, C, and L). All classes should provide appropriate constructors. Supply a program that demonstrates that the subclasses all work properly.

```
class Airplane :
    ...
class Propeller(Airplane) :
    ...
class Jet(Airplane) :
    ...
class Airliner(Jet) :
    ...
class Executive(Jet) :
    ...
```

```
class SalariedEmployee(Employee) :
    def __init__(self, salary) :
        ...
```

```
class Manager(Employee) :
    def __init__(self) :
        super().__init__()
        self.bonus = 0
```

```
def __init__(self, salary) :
    super().__init__(self)
    self.setBaseSalary(salary)
```

_name_baseSalary_bonus

![](img/750b92790cdabe8df976962ba8bc905d_577_0.png)

_numberOfTires_plateNumber

The method is not allowed to access the instance variable _text from the superclass.

The type of the self reference is ChoiceQuestion. Therefore, the display method of ChoiceQuestion is selected, and the method calls itself.

Because there is no ambiguity. The subclass doesn't have a setAnswer method.

```
def getName(self) :
    return "aa " + super().getName()
```

```
def Salary(self) :
    return super().getSalary() + self._bonus
```

An AttributeError exception is raised because the Base class does not define an op3 method.

It prints SubA.

It prints SubB Base

The statement self.op2() would result in a recursive call to the method itself which never terminates.

A TypeError exception will be raised because the definition of the op2 method in the SubB class requires an argument, but the call to the method in op1 does not provide one.

```
class Circle(Oval) :
    def __init__(self, x, y, diameter) :
        super().__init__(x, y, diameter, diameter)
```

RegularPolygon

```
def draw(self, canvas) :
    super().draw(self, canvas)
    last = len(self.vertexList) - 1
    for i in range(last) :
        start = self.vertexList[i]
        end = self.vertexList[i + 1]
        canvas.drawLine(start[0], start[1], end[0], end[1])
    start = self.vertexList[last]
    end = self.vertexList[0]
    canvas.drawLine(start[0], start[1], end[0], end[1])
```

```
def drawWithBounds(shape, canvas) :
    shape.draw(canvas)
    bounds = Rectangle(shape.getX(), shape.getY(), shape.getWidth(), shape.getHeight())
    bounds.setOutline("gray")
    bounds.draw(canvas)
```

```
class ItalianFlag(Group) :
    def __init__(self, width, height) :
        super().__init__()
        partWidth = width / 3
        part = Rectangle(0, 0, partWidth, height)
        self.setColor("green")
        self.add(part)
        part = Rectangle(partWidth * 2, 0, partWidth, height)
        self.setColor("red")
        self.add(part)
        self.add(Line(partWidth, 0, partWidth * 2, 0))
        self.add(Line(partWidth, height, partWidth * 2, height))
```
