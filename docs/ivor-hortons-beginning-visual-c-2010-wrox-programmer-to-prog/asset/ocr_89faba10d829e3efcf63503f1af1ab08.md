```
public:
    // Code as before...

    // The height in meters
    property double meters
    {
        double get();    // Returns the property value
        // You would define the set() function for the property here...
    }

    // Code as before...
```

The get() function for the meters property is now declared but not defined in the Height class, so a definition must be supplied outside the class definition. In the get() function definition in the Height.cpp file, the function name must be qualified by the class name and the property name, so the definition looks like this:

```
double Height::meters::get()
{
    return inchesToMeters(feet*inchesPerFoot+inches);
}
```

The Height qualifier indicates that this function definition belongs to the Height class, and the meters qualifier indicates the function is for the meters property in the class.

Of course, you can define properties for a reference class. Here's an example:

```
ref class Weight
{
private:
    int lbs;
    int oz;

public:
    property int pounds
    {
        int get() { return lbs; }
        void set(int value) { lbs = value; }
    }

    property int ounces
    {
        int get() { return oz; }
        void set(int value) { oz = value; }
    }
};
```

Here, the pounds and ounces properties are used to provide access to the values of the private fields, lbs and oz. You can set values for the properties of a Weight object and access them subsequently like this: