```
return is;
}

friend ostream& operator << (ostream& os, date& dt)
{
    os << dt.d << "/" << dt.m << "/" << dt.y;
    return os;
}

};

int main(void)
{
    date dt;

    cout << "Enter a date \n";
    cin >> dt;
    cout << "The date entered is \n";
    cout << dt;

    return 0;
}
```

# Input-Output:

Enter a date
12
3
1998
The date entered is 12/3/1998

# Explanation

In Program 15.7, the class date is defined with three members d, m and y of int type. An object of type date is to store day, month and year of a date. In the class both the insertion operator >> and the extraction operator are overloaded so that they can be used with an object of date type to accept and display a date. Note that both the functions are friends of the class date.

# 15.6 Overloading the Array Subscript Operator []

So far we have used the [ ] operator with arrays to access the individual elements of the arrays. For example, a[5] denotes the 6th element in the one-dimensional array. We are also aware of the fact that the value within the pair of square brackets should be an integer. C++ allows us to overload this operator so that a non-integer can also be specified within the square brackets as subscripts. Since the overloaded [ ] operator is restricted to being considered as a binary operator, it can take only one argument.