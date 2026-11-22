```
void Employee::setIdNum(int id)
{
    this->idNum = id;
}
void Employee::setPayRate(double rate)
{
    this->payRate = rate;
}
int Employee::getIdNum()
{
    return this->idNum;
}
double Employee::getPayRate()
{
    return this->payRate;
}
```

Figure 7-25 Explicitly using the this pointer with the pointer-to-member operator

Programmers usually do not code their class' member functions as shown in Figure 7-24 or Figure 7-25. The functions work fine without typing the this references. Often, you do not have to be concerned with the this pointer. Although it's helpful to understand how the function knows which object to use, the reference is made automatically, and you don't have to think about it. There are, however, occasions when you might want to use the this pointer explicitly within member functions, and other occasions when you will see the this pointer used in programs. The most common occurrence is when you want to return the pointer that was sent to a function (for example, return (*this).). As another example, you could use the this pointer when an argument to a function has the same identifier as a field. Then you can use the this pointer to identify the object's field. In the version of the Employee class setIdNum() function in Figure 7-26, if you did not include the shaded this pointer, then the value of the local argument idNum would be assigned to itself and the object's idNum would never receive an appropriate value.

```
void Employee::setIdNum(const int idNum)
{
    this->idNum = idNum;
}
```

89 The only type of class member function that does not have a this pointer is a const member function.

Figure 7-26 Using the this pointer to differentiate between an object's field and a local variable with the same identifier