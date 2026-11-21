```
class Employee : IComparable
{
    public int IdNumber {get; set;}
    public double Salary {get; set;}
    int IComparable.CompareTo(Object o)
    {
        int returnVal;
        Employee temp = (Employee)o;
        if(this.IdNumber > temp.IdNumber)
            returnVal = 1;
        else
            if(this.IdNumber < temp.IdNumber)
                returnVal = -1;
            else
                returnVal = 0;
        return returnVal;
    }
}
```

Figure 7-39 Employee class using IComparable interface

The Employee class in Figure 7-39 uses a colon and IComparable in its class header to indicate an interface. The shaded method is an instance method; that is, it “belongs” to an Employee object. When another Employee is passed in as Object o, it is cast as an Employee and stored in the temp variable. The IdNumber values of the this Employee and the passed Employee are compared, and one of three integer values is returned.

For example, if you declare two Employee objects named worker1 and worker2, you can use the following statement:

```
int answer = worker1.CompareTo(worker2);
```

> 39 NOTE
> The controlling "this" object in an instance method is the invoking object.

Within the CompareTo() method in the Employee class, worker1 would be “this” Employee—the controlling Employee in the method. The temp Employee would be worker2. If, for example, worker1 had a higher ID number than worker2, the value of answer would be 1.

Figure 7-40 shows a program that uses the Employee class. The program declares an array of five Employee objects with different ID numbers and salaries; the ID numbers are purposely out of order to demonstrate that the Sort() method works correctly. The program also declares a seekEmp object with an ID number of 222. The program sorts the array, displays the sorted elements, then finds the array element that matches the seekEmp object. Figure 7-41 shows the program execution.