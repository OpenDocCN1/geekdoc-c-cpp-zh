```
{
    if (other == null) return false;

    return (prefix == other.prefix && number == other.number);
}
public override bool Equals(object obj)
{
    return Equals((Employeeid)obj);
}
public static bool operator ==(Employeeid left, Employeeid right)
{
    return left.Equals(right);
}
public static bool operator !=(Employeeid left, Employeeid right)
{
    return !(left == right);
}
}
```

code snippet DictionarySample/Employeeid.cs

The Equals() method that is defined by the IEquatable<T> interface compares the values of two Employeeid objects and returns true if both values are the same. Instead of implementing the Equals() method from the IEquatable<T> interface, you can also override the Equals() method from the Object class:

```
public bool Equals(Employeeid other)
{
    if (other == null) return false;
    return (prefix == other.prefix && number == other.number);
}
```

With the number variable, a value from 1 to around 190,000 is expected for the employees. This doesn't fill the range of an integer. The algorithm used by GetHashCode() shifts the number 16 bits to the left, then does an XOR with the original number, and finally multiplies the result by the hex value 15051505. The hash code is fairly distributed across the range of an integer:

```
public override int GetHashCode()
{
    return (number ^ number << 16) * 0x15051505;
}
```

> On the Internet, you can find a lot more complex algorithms that have a better distribution across the integer range. You can also use the GetHashCode() method of a string to return a hash.

The Employee class is a simple entity class containing the name, salary, and ID of the employee. The constructor initializes all values, and the method ToString() returns a string representation of an instance. The implementation of ToString() uses a format string to create the string representation for performance reasons:

```
[Serializable]
public class Employee
{
    private string name;
    private decimal salary;
```