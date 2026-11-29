```
T data;
};

int main()
{
    NumberContainer<int> A;
    A.SetData(3);
    NumberContainer<int> B;
    B.SetData(4);
    std::cout << Max(A, B).GetData() << std::endl;

    system("pause");
}
```

In the above example, we overload the >= operator by using the operator keyword. An operator can be thought of as a special type of function. The only difference between operators and functions is that functions take their input parameters in their parentheses in the form of a comma-separated list, whereas operators don't use parentheses. Binary operators (operators which take two inputs) perform some action on the item immediately to the left and immediately to the right of the operator, such as the comparison operator >= . Some operators only act on a single input, such as the pre-increment and post-increment operators.

We overload the >= operator, specifying the return type to be bool . The input parameter is the object to the right of the >= when the operator is used. It must be of type NumberContainer<T> because we are defining the operator overload for the NumberContainer class. In the function we use the ternary operator to compare data from the current class with the value returned by GetData from the object to the right of the operator. When two objects of type NumberContainer are compared with the >= operator, the object to the left calls the operator overload function, and the object to the right is passed into it. In the above program, we create two objects of type NumberContainer<int> . We call SetData to give their data members values. We then print to the screen the result of Max(A,