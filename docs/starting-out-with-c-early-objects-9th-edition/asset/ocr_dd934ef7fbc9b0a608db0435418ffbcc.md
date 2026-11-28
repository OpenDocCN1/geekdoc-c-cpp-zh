35. public

37. initialization list, constructor

39. Inventory trivet = {555, 110};

```
struct TempScale
{ double fahrenheit;
  double celsius;
};
struct Reading
{ int windSpeed;
  double humidity;
  TempScale temperature;
};
Reading today;
today.windSpeed = 37;
today.humidity = .32;
today.temperature.fahrenheit = 32;
today.temperature.celsius = 0;
```

```
void inputReading(Reading &r)
{
 cout << "Enter the wind speed: ";
 cin >> r.windSpeed;
 cout << "Enter the humidity: ";
 cin >> r.humidity;
 cout << "Enter the fahrenheit temperature: ";
 cin >> r.temperature.fahrenheit;
 cout << "Enter the celsius temperature: ";
 cin >> r.temperature.celsius;
}
```

+   45. A) valid B) invalid C) invalid D) valid

```
Inventory(string id = 0, string descrip = "new", int qty = 0)
{ prodID = id; prodDescription = descrip; qtyInStock = qty; }
```

+   49. A) The structure declaration has no tag.
+   B) The semicolon is missing after the closing brace.

+   51. A) The Names structure needs a constructor that accepts 2 strings.
+   B) Structure members cannot be initialized in the structure declaration.

53. A) The semicolon should not appear after the word DumbBell in the class declaration.

Even though the weight member variable is private by default, it should be preceded with the private access specifier.

Because the setWeight member function is defined outside the class declaration, its function header must appear as:

void DumbBell::setWeight(int w)

The line that reads: DumbBell.setWeight(200);
should read: bar.setWeight(200);

Because the weight member variable is private, it cannot be accessed outside the class, so the cout statement cannot legally output bar.weight. There needs to be a public getWeight() function that the main program can call.