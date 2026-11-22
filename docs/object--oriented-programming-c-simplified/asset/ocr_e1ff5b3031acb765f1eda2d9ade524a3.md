```
string obj;
getch();
obj.input();
cout << "String are \n";
obj.show();
getch();
}
OUTPUT :
Enter a string
hari
Enter a string
vijay
Enter a string
mohan
Enter a string
ranjana
Enter a string
anjana
String are
hari
vijay
mohan
ranjana
anjana
```

EXPLANATION : char str[S] [15] denotes an array of 5 string each can have maximum 14 characters. We take input using for loop in each string (str[0], str[1], ....str[4]) and display the same using function show().

# 6.6 PASSING AND RETURNING OBJECT

Similar to returning and passing arguments to function of basic type like int, char, double, float, char* etc. we can pass objects of class to functions and even return objects from functions. To pass object we have simply write in the declaration of function, the base name whose objects we will be passing. Similarly for returning an object we will have to write class name as return type. For example for a function show which takes an object of demo class type and return an object of demo class we write the declaration as :

```
demo show(demo);
```