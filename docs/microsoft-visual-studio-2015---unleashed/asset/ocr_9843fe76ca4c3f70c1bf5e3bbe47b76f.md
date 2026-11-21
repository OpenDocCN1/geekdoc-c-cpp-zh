```
partial class Employee {
    double _salary;

    public double Salary {
        get {
            return _salary;
        }
        set {
            _salary = value;
            SalaryChanged();
        }
    }

    partial void SalaryChanged();
}
```