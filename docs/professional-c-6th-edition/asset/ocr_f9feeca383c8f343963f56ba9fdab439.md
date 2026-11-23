# # Referring to Parent Names

When you override a member function in a derived class, you are effectively replacing the original as far as other code is concerned. However, that parent version of the member function still exists, and you may want to make use of it. For example, an overridden member function would like to keep doing what the base class implementation does, plus something else. Take a look at the `getTemperature()` member function in the `WeatherPrediction` class that returns a string representation of the current temperature:

```
```
export class WeatherPrediction
{
    public:
        virtual std::string getTemperature() const;
        // Remainder omitted for brevity.
};
```
```

You can override this member function in the `MyWeatherPrediction` class as follows:

```
```
export class MyWeatherPrediction : public WeatherPrediction
{
    public:
        std::string getTemperature() const override;
        // Remainder omitted for brevity.
};
```
```

Suppose the derived class wants to add °F to the string by first calling the base class’s `getTemperature()` member function and then adding "F to it. You might write this as follows:

```
```
string MyWeatherPrediction::getTemperature() const
{
    // Note: \u00B0 is the ISO/IEC 10646 representation of the degree symbol.
    return WeatherPrediction::getTemperature() + "\u00B0F"; // BUG
}
```
```

However, this does not work because, under the rules of name resolution for C++, it first resolves against the local scope, then resolves against the class scope, and as a result ends up calling `MyWeatherPrediction::getTemperature()`. This causes an infinite recursion until you run out of stack space (some compilers detect this error and report it at compile time).

To make this work, you need to use the scope resolution operator as follows:

```
```
string MyWeatherPrediction::getTemperature() const
{
    // Note: \u00B0 is the ISO/IEC 10646 representation of the degree symbol.
    return WeatherPrediction::getTemperature() + "\u00B0F";
}
```
```

> **NOTE** Microsoft Visual C++ supports the non-standard `__super` keyword (with two underscores). This allows you to write the following:
> 
> ```
> return __super::getTemperature() + "\u00B0F";
> ```