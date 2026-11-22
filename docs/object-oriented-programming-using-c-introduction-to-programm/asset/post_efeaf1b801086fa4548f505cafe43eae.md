
```cpp
class Convertible: public Car
{
    private:
        bool isTopUp;
    public:
        void putTopUp();
        void putTopDown();
        void showCar();
};
```

- 3. The functions putTopUp() and putTopDown() set the isTopUp field to true and false respectively.

```cpp
void Convertible::putTopUp()
{
    isTopUp = true;
}
void Convertible::putTopDown()
{
    isTopUp = false;
}
```

- 4. The showCar() function overrides the parent class function with the same name. It calls the parent class function to display the status of the ignition and speed, then also displays an appropriate message based on the status of the isTopUp field.

```cpp
void Convertible::showCar()
{
    Car::showCar();
    if(isTopUp)
        cout << "Top is up." << endl;
    else
        cout << "Top is down." << endl;
}
```

- 5. Finally, create a main() function that declares a Convertible object and uses the functions to start the Convertible, set the speed, put the top down and up, and so on.

```cpp
int main()
{
    Convertible myCar;
    myCar.turnIgnitionOn();
    myCar.setSpeed(35);
    myCar.putTopDown();
    myCar.showCar();
    myCar.setSpeed(70);
    myCar.showCar();
    myCar.putTopUp();
    myCar.turnIgnitionOff();
    myCar.showCar();
    return 0;
}
```

- 6. Save the file again as Convertible.cpp. Compile and run the program. The output looks like Figure 10-31. Notice that the Convertible object has access to all the Car functions as well as its own more specific functions.

![](img/931ae0131a3043a96531f0f62c6ccd8c_511_0.png)

Figure 10-31 Output of Convertible.cpp program

## CREATING ANOTHER CHILD CLASS

In the next set of steps, you create a RaceCar class as a child of the Car class you created earlier. A RaceCar has all the attributes of a Car, but its maximum allowed speed is higher.

- 1. Open the Car.cpp file. Remove the main() function and save the modified file as RaceCar.cpp.

- 2. Change the Car class private access specifier to protected so that when you extend the Car class, its child can use the Car data fields directly.

- 3. At the bottom of the file, define the RaceCar class to extend Car and include one new setSpeed() function that overrides the Car class setSpeed() function.

```cpp
class RaceCar: public Car
{
    public:
    void setSpeed(int mph);
};
```

- 4. Implement the RaceCar::setSpeed() function so that it sets the RaceCar speed to the value passed into the function, as long as the speed is not more than 200 miles per hour. Recall that the Car speed limit is only 65 miles per hour.

```cpp
void RaceCar::setSpeed(int mph)
{
    const int MAX_SPEED = 200;
    if(isIgnitionOn())
    if(mph < MAX_SPEED)
    speed = mph;
    else
    speed = MAX_SPEED;
    else
    cout << "Can't set speed - ignition is off!" << endl;
}
```

- 5. Write a main() function that instantiates a Car and a RaceCar. Use the setSpeed() function to attempt to set the speed of each object to 80, and then display the results.

```cpp
int main()
{
    Car aCar;
    RaceCar aRaceCar;
    aCar.turnIgnitionOn();
    aCar.setSpeed(80);
    cout << "Car at 80 mph: ";
    aCar.showCar();
    aRaceCar.turnIgnitionOn();
    aRaceCar.setSpeed(80);
    cout << "Race car at 80 mph: ";
    aRaceCar.showCar();
    return 0;
}
```

- 6. Save the file as RaceCar.cpp and compile it. Execute the program. The results appear in Figure 10-32. When you attempt to set the Car speed to 80, it is reduced to 65. However, 80 is an acceptable speed for a RaceCar. Each object uses its own class' version of the setSpeed() function.

![](img/931ae0131a3043a96531f0f62c6ccd8c_512_0.png)

Figure 10-32 Output of RaceCar.cpp program

- 7. Change the speed values for the Car and the RaceCar, then compile and run the program again to ensure that the functions work correctly, whether the set speed is higher or lower than the cutoff values of 65 and 200.

## USING MULTIPLE INHERITANCE

In the next set of steps, you create a new class ConvertibleRaceCar that inherits from both Convertible and RaceCar.

- 1. Either paste the definitions of the three classes Car, Convertible, and RaceCar into the same file, or start a new file and use #include statements to include these files in a new file.

- 2. Create the ConvertibleRaceCar class which contains no new data members or functions of its own.

```cpp
class ConvertibleRaceCar : public Convertible, public RaceCar
{
};
```

- 3. Add a main() function that instantiates a ConvertibleRaceCar and tests all the functions that originated with the parent classes--attempting to set various speeds and lowering and raising the top.

```cpp
int main()
{
    ConvertibleRaceCar aCar;
    aCar.turnIgnitionOn();
    aCar.setSpeed(30);
    cout << "Car at 30 mph: ";
    aCar.showCar();
    aCar.putTopDown();
    aCar.setSpeed(80);
    cout << "Car at 80 mph with top down: ";
    aCar.showCar();
    aCar.putTopUp();
    aCar.setSpeed(210);
    cout << "Car at 210 mph with top up: ";
    aCar.showCar();
    return 0;
}
```

- 4. Save the file as ConvertibleRaceCar.cpp and compile the program. You should receive error messages that indicate functions such as turnIgnitionOn() are ambiguous because they exist in both parent classes. To rectify this, add the keyword virtual to the class headers of the Convertible and RaceCar classes as shown in the shaded sections here:

```cpp
class Convertible : virtual public Car
class RaceCar : virtual public Car
```

Adding the virtual keyword insures that the members of the original base class, Car, are inherited only once.

- 5. Save the file, compile, and execute it again. The output appears in Figure 10-33. Even though the ConvertibleRaceCar class has no members of its own, it has access to all the nonprivate data fields and functions of its ancestors.

![](img/931ae0131a3043a96531f0f62c6ccd8c_513_0.png)

Figure 10-33 Output of ConvertibleRaceCar.cpp program

## CHAPTER SUMMARY

- ¶1 Inheritance in C++ means you can create classes that derive their attributes from existing classes; in other words, a newly created class can absorb all the data fields and functions of a class already being used. When one class is derived from another, the original class is the parent class, base class, superclass, or ancestor; the derived class is a child class, subclass, or descendant.

- ¶2 To be truly “object-oriented,” a programming language must allow inheritance. Programs in which you derive new classes from existing classes offer several advantages; much of the code needed for your class is already written and tested.

- ¶3 To create a derived class, you include the keyword class, the derived class name, a colon, a class access specifier (either public, private, or protected), the base class name, an opening brace, class definition statements, a closing brace, and a semicolon.

- ¶4 When a class serves as a base class to other classes, all of its members are included when you create an object from a derived class. However, the members of the base class that are private are not directly accessible from within the child class functions. The access specifiers follow these rules: private data and functions can be accessed only within a class, protected data and functions can be accessed only by class functions or functions in child classes, and public data and functions can be accessed anywhere. The following are never inherited: constructors, destructors, friend functions, static data members, static member functions, overloaded new operators, and overloaded = operators.

- ¶5 When you define a derived class, you can insert one of the three class access specifiers (public, private, or protected) just prior to the base class name. C++ programmers usually use the public access specifier for inheritance. A class’s private data can be accessed only by a class’s member functions (or friend functions), and not by any functions in derived classes. If a class serves as a base class, most often its data members are protected—or the data members are private and public functions are provided to retrieve the values. The inheritance access specifier in derived classes is most often public, so that the derived class can refer to all nonprivate data and functions of the base class, and the nonprivate base class members retain their original accessibility level in the derived classes. When a class is derived from another derived class, the newly derived class never has any more liberal access to a base class member than does its immediate predecessor.

- ¶6 Nine inheritance access specifier combinations are possible: base class members that are private, protected, or public can be inherited with private, protected, or public access. In addition, you can override the class access specifier for any derived class member. For most C++ classes, data is private or protected, and most functions are public. Most inheritance is activated with public access so that child class members retain the same access that’s available in the parent class. However, you can achieve a variety of effects by inheriting with any of the three access specifiers, and overriding the access specifier for particular child class members.

- ¶7 Any child class function with the same name and argument list as the parent overrides the parent function; any child class function with the same name as the parent, yet with an argument that differs from the parent’s, overloads the parent function. When any
