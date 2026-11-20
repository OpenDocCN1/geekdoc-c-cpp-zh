```
return color;
}
//Its private - so not accessible outside class
private string GetEngineMakeFormula()
{
    return formula;
}
}

public class Program
{
    public static void Main(string[]
args)
    {
        Car objCar = new Car();
        Console.WriteLine("Car
mileage is : " + objCar.GetMileage()); // accessible outside "Car"
        Console.WriteLine("Car color
is : " + objCar.GetColor()); //accessible outside "Car"
        //we can't call this method
        as it is inaccessible outside "Car"
        //objBike.GetEngineMakeFormula(); // commented because we can't access it
        Console.Read();
    }
}
```

+   - Car mileage is: 65.
+   - Car color is: Black