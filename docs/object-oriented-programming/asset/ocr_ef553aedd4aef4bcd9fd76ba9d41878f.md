```
*a = *b;
*b = c;
cout<<"Swap: After Swap a = "<<*a<<" and b = "<<*b<<endl;
}
```

# Output:

```
Main: before Swap num1 = 40 and num2 = 60
Swap: Before swap a = 40 and b = 60
Swap: After Swap a = 60 and b = 40
Main: After swap num1 = 60 and num2 = 40
```

In Listing 38, after calling the swap() function, the value of the num1 and num2 variables is changed because when the swap() function is called, the compiler does not create new variable as in case of call by value. The addresses of the num1 and num2 variables are passed by using the & operator and the value is accessed by using the * operator in the swap() function. In the swap(&num1, &num2) function, the address of the num1 and num2 variable is passed as an argument and the swapping of values is done on the same memory location of the num1 and num2 variables. Therefore, after calling swap() function, the value of num1 and num2 is changed.

Apart from passing values as function parameter, you can also pass arrays as function parameter. Let's discuss how to pass array to a function in the following section.

# Passing Array to a Function

You can pass an array to a function by passing an array name and size of array as an argument. While calling a function by using array, you have to pass only array name (size of array is not required). Whereas, while declaring or defining the function, you need to pass the array name as well its size as method parameter. Listing 39 shows how to pass an array to a function in the Func11.cpp file (you can find the Func11.cpp file on the CD in the code/chapter 2 folder):

# Listing 39: Passing an Array to a Function

```
#include <iostream.h>

int main()
{
void display(int array[20], int size);
int array[20], size, i;
cout<<"Enter size of array : ";
cin>>size;
for(i=0;i<size;i++)
{
cout<<"Enter element of array["<<i<<"]: ";
cin>>array[i];
}
cout<<endl;
display(array, size);
return 0;
}
void display(int array[20], int n)
{
int i;
```