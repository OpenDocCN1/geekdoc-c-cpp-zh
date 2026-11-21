```
class Employee : System.Dynamic.DynamicObject
{
    Hashtable _memberData;

    public Employee(Hashtable employeeData)
    {
        _memberData = employeeData;
    }
}
```