# DISPLAY 4.15 Using Namespaces (part 2 of 2)

```
int main( )
{
   using namespace std;

   double radius_of_both, area_of_circle, volume_of_sphere;

   cout << "Enter a radius to use for both a circle\n"
        << "and a sphere (in inches): ";
   cin >> radius_of_both;

   area_of_circle = area(radius_of_both);
   volume_of_sphere = volume(radius_of_both);

   cout << "Radius = " << radius_of_both << " inches\n"
        << "Area of circle = " << area_of_circle
        << " square inches\n"
        << "Volume of sphere = " << volume_of_sphere
        << " cubic inches\n";

   return 0;
}

double area(double radius)
{
   using namespace std;
   return (PI * pow(radius, 2));
}

double volume(double radius)
{
   using namespace std;
   return ((4.0/3.0) * PI * pow(radius, 3));
}
```

> The sample dialogue for this program would be the same as the one for the program in Display 4.12.

# SELF-TEST EXERCISES

20. If you use a variable in a function definition, where should you declare the variable? In the function definition? In the main part of the program? Any place that is convenient?