
## DISPLAY 11.10 Program for a Class with an Array Member (part 1 of 2)

```
//This is a definition for the class
//TemperatureList. Values of this type are lists of Fahrenheit temperatures.

#include <iostream>
#include <cstdlib>
using namespace std;

const int MAX_LIST_SIZE = 50;

class TemperatureList
{
public:
TemperatureList( );
//Initializes the object to an empty list.

void add_temperature(double temperature);
//Precondition: The list is not full.
//Postcondition: The temperature has been added to the list.

bool full( ) const;
//Returns true if the list is full; false otherwise.

friend ostream& operator <<(ostream& outs,
const TemperatureList& the_object);
//Overloads the << operator so it can be used to output values of
//type TemperatureList. Temperatures are output one per line.
//Precondition: If outs is a file output stream, then outs
//has already been connected to a file.
private:
double list[MAX_LIST_SIZE]; //of temperatures in Fahrenheit
int size; //number of array positions filled
};

//This is the implementation for the class TemperatureList.

TemperatureList::TemperatureList( ) : size(0)
{
//Body intentionally empty.
}

void TemperatureList::add_temperature(double temperature)
{//Uses iostream and cstdlib:
if ( full( ) )
{
cout << "Error: adding to a full list.\n";
exit(1);
}
```

## DISPLAY 11.10 Program for a Class with an Array Member (part 2 of 2)

```
47         else
48         {
49             list[size] = temperature;
50             size = size + 1;
51         }
52     }
53
54     bool TemperatureList::full( ) const
55     {
56         return (size == MAX_LIST_SIZE);
57     }
58
59     //Uses iostream:
60     ostream& operator <<(ostream& outs, const TemperatureList& the_object)
61     {
62         for (int i = 0; i < the_object.size; i++)
63             outs << the_object.list[i] << " F\n";
64         return outs;
65     }
```

## SELF-TEST EXERCISES

- 21. Change the class TemperatureList given in Display 11.10 by adding a member function called get_size, which takes no arguments and returns the number of temperatures on the list.

- 22. Change the type TemperatureList given in Display 11.10 by adding a member function called get_temperature, which takes one int argument that is an integer greater than or equal to 0 and strictly less than MAX_LIST_SIZE. The function returns a value of type double, which is the temperature in that position on the list. So, with an argument of 0, get_temperature returns the first temperature; with an argument of 1, it returns the second temperature, and so forth. Assume that get_temperature will not be called with an argument that specifies a location on the list that does not currently contain a temperature.

## 11.4 CLASSES AND DYNAMIC ARRAYS

> With all appliances and means to boot.
> WILLIAM SHAKESPEARE, King Henry IV, Part III

A dynamic array can have a base type that is a class. A class can have a member variable that is a dynamic array. You can combine the techniques you learned about classes and the techniques you learned about dynamic arrays in just about any way. There are a few more things to worry about when using classes and dynamic arrays, but the basic techniques are the ones that you have already used. Let’s start with an example.

### PROGRAMMING EXAMPLE A String Variable Class

In Chapter 8 we showed you how to define array variables to hold C strings. In the previous section you learned how to define dynamic arrays so that the size of the array can be determined when your program is run. In this example we will define a class called StringVar whose objects are string variables. An object of the class StringVar will be implemented using a dynamic array whose size is determined when your program is run. So objects of type StringVar will have all the advantages of dynamic arrays, but they will also have some additional features. We will define StringVar’s member functions so that if you try to assign a string that is too long to an object of type StringVar, you will get an error message. The version we define here provides only a small collection of operations for manipulating string objects. In Programming Project 1 you are asked to enhance the class definition by adding more member functions and overloaded operators.

Since you could use the standard class string, as discussed in Chapter 8, you do not really need the class StringVar, but it will be a good exercise to design and code it.

### Constructors

The definition for the type StringVar is given in Display 11.11. One constructor for the class StringVar takes a single argument of type int. This argument determines the maximum allowable length for a string value stored in the object. A default constructor allows an object with a maximum allowable length of 100. Another constructor takes an array argument that contains a C string of the kind discussed in Chapter 8. Note that this means the argument to this constructor can be a quoted string. This constructor initializes the object so that it can hold any string whose length is less than or equal to the length of its argument, and it initializes the object’s value to a copy of the value of its argument. For the moment, ignore the constructor that is labeled Copy constructor. Also ignore the member function named ~StringVar. Although you may also like, ~StringVar is not a constructor. We will discuss these two new kinds of member functions in later subsections. The meanings of the remaining member functions for the class StringVar are straight forward.

### Size of string value

A simple demonstration program is given in Display 11.11. Two objects, your_name and our_name, are declared within the definition of the function conversation. The object your_name can contain any string that is max_name_size or fewer characters long. The object our_name is initialized to the string value “Borg” and can have its value changed to any other string of length 4 or less.

## DISPLAY 11.11 Program Using the StringVar Class (part 1 of 2)

```
1 //This is the definition for the class StringVar
2 //whose values are strings. An object is declared as follows.
3 //Note that you use (max_size), not [max_size]
4 //StringVar the_object(max_size);
5 //where max_size is the longest string length allowed.
6 #include <iostream>
7 using namespace std;
8
9 class StringVar
10 {
11 public:
12 StringVar(int size);
13 //Initializes the object so it can accept string values up to size
14 //in length. Sets the value of the object equal to the empty string.
15
16 StringVar( );
17 //Initializes the object so it can accept string values of length 100
18 //or less. Sets the value of the object equal to the empty string.
19
20 StringVar(const char a[]);
21 //Precondition: The array a contains characters terminated with '\0'.
22 //Initializes the object so its value is the string stored in a and
23 //so that it can later be set to string values up to strlen(a) in length.
24
25 StringVar(const StringVar& string_object);
26 //Copy constructor.
27
28 ~StringVar( );
29 //Returns all the dynamic memory used by the object to the freestore.
30
31 int length( ) const;
32 //Returns the length of the current string value.
33
34 void input_line(istream& ins);
35 //Precondition: If ins is a file input stream, then ins has been
36 //connected to a file.
37 //Action: The next text in the input stream ins, up to '\n', is copied
38 //to the calling object. If there is not sufficient room, then
39 //only as much as will fit is copied.
40
41 friend ostream& operator <<(ostream& outs, const StringVar& the_string);
42 //Overloads the << operator so it can be used to output values
43 //of type StringVar
44 //has already been connected to a file.
```

## DISPLAY 11.11 Program Using the StringVar Class (part 2 of 2)

```
45 private:
46 char *value; //pointer to dynamic array that holds the string value.
47 int max_length; //declared max length of any string value.
48 };
49
50
51 <The definitions of the member functions and overloaded operators go here>
52
53 //Program to demonstrate use of the class StringVar.
54
55 void conversation(int max_name_size);
56 //Carries on a conversation with the user.
57
58 int main( )
59 {
60 using namespace std;
61 conversation(30);
62 cout << "End of demonstration.\n";
63 return 0;
64 }
65
66 //This is only a demonstration function:
67 void conversation(int max_name_size)
68 {
69 using namespace std;
70
71 StringVar your_name(max_name_size), our_name("Borg");
72
73 cout << "What is your name?\n";
74 your_name.input_line(cin);
75 cout << "We are "<< our_name << endl;
76 cout << "We will meet again " << your_name << endl;
77 }
```

Memory is returned to the freestore when the function call ends.

Determines the size of the dynamic array

### Sample Dialogue

> What is your name?
> Kathryn Janeway
> We are Borg
> We will meet again Kathryn Janeway
> End of demonstration
