```
void abc(int n, char ch)
{
for(int i = 1; i <= n; i++)
cout<<ch;
cout<<"\n";
}
int abc(int n)
{
for(int i = 1; i <= n; i++)
cout<<"*";
}
```

# Function Templates

It is the feature of C++ programming language that provides a facility to create generic functions. A generic function is a function that can take any data type values as arguments or parameters. When we declare a function of specified type arguments and return type then it works only for that specified data. For example if we declare a function that adds two integer values then it will work only if we pass two integer values to its parameters. This function will not work for other data type values, similarly, if we declare a function that adds two float values then it will work only if we pass two float values to it and it will not work for other data type values. This is the drawback and limitation of the ordinary functions. When we declare a single function multiple times in a program for different data type values then it produces redundancy and wastes the memory space to repeat a single function again and again for different arguments or parameters list. The generic functions mechanism solved the drawback and limitation of the ordinary functions. Using this mechanism we can declare a single function for all the data type values. For example, if we declare a generic function (function template) to add two values then it will work for all the data type values and can add different values such as integer, float, double, long and long double values in a single memory location. Therefore, this mechanism reduces the redundancy and saves the memory space.