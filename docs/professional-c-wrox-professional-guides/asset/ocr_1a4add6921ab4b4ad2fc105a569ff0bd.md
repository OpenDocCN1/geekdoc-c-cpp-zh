You can override this method in the `MyWeatherPrediction` class as follows:

```
```cpp
class MyWeatherPrediction : public WeatherPrediction
{
    public:
        virtual std::string getTemperature() const;
    // Omitted for brevity
};
```
```

Code snippet from WeatherPrediction/MyWeatherPrediction.h

Suppose the subclass wants to add °F to the string by first calling the superclass `getTemperature()` method and then adding °F to the string. You might want to try to write this as follows:

```
```cpp
string MyWeatherPrediction::getTemperature() const
{
    return getTemperature() + "°F"; // BUG
}
```
```

However, this will not work because, under the rules of name resolution for C++, it first resolves against the local scope, then the class scope, and as a consequence will end up calling `MyWeatherPrediction::getTemperature()`. This will result in an infinite recursion until you run out of stack space (some compilers detect this error and report it at compile time).

To make this work, you need to use the scope resolution operator as follows:

```
```cpp
string MyWeatherPrediction::getTemperature() const
{
    return WeatherPrediction::getTemperature() + "°F";
}
```
```

Code snippet from WeatherPrediction/MyWeatherPrediction.cpp

> > Microsoft Visual C++ supports the `__super` keyword (with two underscores). This allows you to write the following:
> >
> > `return __super::getTemperature() + "°F";`

Calling the parent version of the current method is a commonly used pattern in C++. If you have a chain of subclasses, each might want to perform the operation already defined by the superclass but add their own additional functionality as well.

As another example, imagine a class hierarchy of types of books. A diagram showing such a hierarchy is shown in Figure 8-4.

![](bbox=[0.72, 0.76, 0.93, 0.92])