```
catch (int)
{
    cout << "Error occurred " << endl;
}
```

# 16.1 Show the output of the following code with input 120.

```
#include <iostream>
using namespace std;

int main()
{
    cout << "Enter a temperature: ";
    double temperature;
    cin >> temperature;

    try
    {
        cout << "Start of try block ..." << endl;
        if (temperature > 95)
            throw temperature;
        cout << "End of try block ..." << endl;
    }
    catch (double temperature)
    {
        cout << "The temperature is " << temperature << endl;
        cout << "It is too hot" << endl;
    }

    cout << "Continue ..." << endl;

    return 0;
}
```

# 16.2 What would be the output for the preceding code if the input were 80?

# 16.3 Would it be an error if you changed

```
catch (double temperature)
```

in the preceding code to the following?

```
catch (double)
{
    cout << "It is too hot" << endl;
}
```

# 16.3 Exception-Handling Advantages

Exception handling enables the caller of the function to process the exception thrown from a function.

Listing 16.3 demonstrates how an exception is created, thrown, caught, and handled. You may wonder about the benefits. To see them, we rewrite Listing 16.3 to compute a quotient using a function as shown in Listing 16.4.