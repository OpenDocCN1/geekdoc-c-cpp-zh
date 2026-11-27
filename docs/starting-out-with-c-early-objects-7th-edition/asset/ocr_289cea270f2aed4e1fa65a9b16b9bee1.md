Multiple assignment statements work because the built-in assignment operator is implemented so that it returns the value of its left operand after the assignment has been performed. Thus in this statement, the expression b = c causes c to be assigned to b and then returns the value of b. The return value is then stored in a.

To make an overloaded assignment operator behave similarly, we must redefine the operator function so that it also returns a reference to its left operand. In particular, assignment has been performed. In particular, we need to declare the operator function to have a return type of the same type as the class. This is shown in our final modification of the NumberArray class:

```
class NumberArray
{
private:
    double *a;
    int size;
public:
    NumberArray operator=(const NumberArray& right);
    NumberArray(const NumberArray&);
    NumberArray(double value, int size);
    ~NumberArray() { if (size > 0) delete [] a; }
    void setValue(double value);
    double getValue(int i) const;
};
```

The only modification we need to make to the assignment operator function is to add a statement at the very end returning the value of its left operand. Since the assignment is equivalent to the statement

```
left.operator=(right);
```

returning the value of the left operand is accomplished by the operator function returning the value of the object through which it is called. Recall that C++ makes available to each call of a non-static member function, the address of the object through which the call is being made, and that the address of that object is accessed