# # INHERITANCE FOR REUSE

Now that you are familiar with the basic syntax for inheritance, it’s time to explore one of the main reasons that inheritance is an important feature of the C++ language. Inheritance is a vehicle that allows you to leverage existing code. This section presents an example of inheritance for the purpose of code reuse.

# ## The WeatherPrediction Class

Imagine that you are given the task of writing a program to issue simple weather predictions, working with both Fahrenheit and Celsius. Weather predictions may be a little bit out of your area of expertise as a programmer, so you obtain a third-party class library that was written to make weather predictions based on the current temperature and the current distance between Jupiter and Mars (hey, it’s plausible). This third-party package is distributed as a compiled library to protect the intellectual property of the prediction algorithms, but you do get to see the class definition. The WeatherPrediction class definition is as follows:

```
```cpp
// Predicts the weather using proven new-age techniques given the current
// temperature and the distance from Jupiter to Mars. If these values are
// not provided, a guess is still given but it's only 99% accurate.
class WeatherPrediction
{
public:
    // Virtual destructor
    virtual ~WeatherPrediction() ;
    // Sets the current temperature in Fahrenheit
    virtual void setCurrentTempFahrenheit(int temp) ;
    // Sets the current distance between Jupiter and Mars
    virtual void setPositionOfJupiter(int distanceFromMars) ;
    // Gets the prediction for tomorrow's temperature
    virtual int getTomorrowTemp() const ;
    // Gets the probability of rain (0 means
    // definite rain. 1 means no chance of rain.
    virtual double getChanceOfRain() const ;
    // Displays the result to the user in this format:
    // Result: x.xx chance. Temp. xx
    virtual void showResult() const ;
    // Returns a string representation of the temperature
    virtual std::string getTemperature() const ;
private:
    int mCurrentTempFahrenheit;
    int mDistanceFromMars;
};
```
```

Note that this class marks all methods as virtual, because the class presumes that its methods might be overridden in a derived class.