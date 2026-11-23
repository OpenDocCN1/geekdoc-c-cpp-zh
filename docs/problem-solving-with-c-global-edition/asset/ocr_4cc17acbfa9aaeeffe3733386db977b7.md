# DISPLAY 11.10 Program for a Class with an Array Member (part 2 of 2)

```
47             else
48             {
49                 list[size] = temperature;
50                 size = size + 1;
51             }
52         }
53
54         bool TemperatureList::full( ) const
55         {
56             return (size == MAX_LIST_SIZE);
57         }
58
59         //Uses iostream:
60         ostream& operator <<(ostream& outs, const TemperatureList& the_object)
61         {
62             for (int i = 0; i < the_object.size; i++)
63                 outs << the_object.list[i] << " F\n";
64             return outs;
65         }
```

# SELF-TEST EXERCISES

+   21. Change the class TemperatureList given in Display 11.10 by adding a member function called get_size, which takes no arguments and returns the number of temperatures on the list.

+   22. Change the type TemperatureList given in Display 11.10 by adding a member function called get_temperature, which takes one int argument that is an integer greater than or equal to 0 and strictly less than MAX_LIST_SIZE. The function returns a value of type double, which is the temperature in that position on the list. So, with an argument of 0, get_temperature returns the first temperature; with an argument of 1, it returns the second temperature, and so forth. Assume that get_temperature will not be called with an argument that specifies a location on the list that does not currently contain a temperature.

# 11.4 CLASSES AND DYNAMIC ARRAYS

> With all appliances and means to boot.
> WILLIAM SHAKESPEARE, King Henry IV, Part III

A dynamic array can have a base type that is a class. A class can have a member variable that is a dynamic array. You can combine the techniques you