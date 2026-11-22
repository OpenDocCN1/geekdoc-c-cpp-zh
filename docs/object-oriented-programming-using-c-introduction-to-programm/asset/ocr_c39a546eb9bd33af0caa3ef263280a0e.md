3. Add a main() function that instantiates a ConvertibleRaceCar and tests all the functions that originated with the parent classes--attempting to set various speeds and lowering and raising the top.

```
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

4. Save the file as ConvertibleRaceCar.cpp and compile the program. You should receive error messages that indicate functions such as turnIgnitionOn() are ambiguous because they exist in both parent classes. To rectify this, add the keyword virtual to the class headers of the Convertible and RaceCar classes as shown in the shaded sections here:

```
class Convertible : virtual public Car
class RaceCar : virtual public Car
```

Adding the virtual keyword insures that the members of the original base class, Car, are inherited only once.

5. Save the file, compile, and execute it again. The output appears in Figure 10-33. Even though the ConvertibleRaceCar class has no members of its own, it has access to all the nonprivate data fields and functions of its ancestors.

![](bbox=[0.2, 0.74, 0.83, 0.89])

Figure 10-33 Output of ConvertibleRaceCar.cpp program