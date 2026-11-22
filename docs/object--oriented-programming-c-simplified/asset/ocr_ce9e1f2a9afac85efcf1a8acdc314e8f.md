```
s += arr[i];
return s;
}
};
void main( )
{
demo<int, 3>d1;
cout << "Sum = " << d1.sum( ) << endl;
demo<float,4 >d2;
cout << "Sum = " << d2.sum( ) << endl;
demo < long,5 >d3;
cout << "Sum = " << d3.sum( ) << endl;
}
OUTPUT :
Enter 3 int numbers
2 45 67
Sum = 114
Enter 4 float numbers
1.2 3.4 3.3 4.5
Sum = 12.4
Enter 5 long numbers
12345
234567
76543
34567
127865
Sum = 485815
```

EXPLANATION : In the program, the class template contains a fixed argument size of type int. In the main when template class is instantiated for different data types, second argument remain fixed which denotes size of the array.

# 13.4 PONDERABLE POINTS

+   1. Template is the mechanism which allows us to declare generic classes and functions.
+   2. Use of one function or class that works for all data types is generalization. With the help of templates and functions we can create generic data types and this idea leads to generic programming. In the generic programming generic data types are passed as argument to function and classes.
+   3. A template is created using the keyword template followed by generic data type name using keyword class as : - template<class T>.