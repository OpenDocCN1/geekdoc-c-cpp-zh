gallon, but this value is returned from a separate method specifically so that a derived class can override it. Such a derived class is shown here:

```
class EfficientCarMilesEstimator : public MilesEstimator
{
private:
    virtual int getMilesPerGallon() const override;
};
```

The implementation is as follows:

```
int EfficientCarMilesEstimator::getMilesPerGallon() const
{
    return 35;
}
```

By overriding this one private method, the new class completely changes the behavior of existing, unmodified, public methods. The getMilesLeft( ) method in the base class automatically calls the overridden version of the private getMilesPerGallon( ) method. An example using the new class is shown here:

```
EfficientCarMilesEstimator myEstimator;
myEstimator.setGallonsLeft(2);
cout << "Efficient estimator can go " << myEstimator.getMilesLeft()
     << " more miles." << endl;
```

This time, the output reflects the overridden functionality:

```
Efficient estimator can go 70 more miles.
```

> NOTE Overriding private and protected methods is a good way to change certain features of a class without a major overhaul.

# The Base Class Method Has Default Arguments

Derived classes and base classes can each have different default arguments, but the arguments that are used depend on the declared type of the variable, not the underlying object. Following is a simple example of a derived class that provides a different default argument in an overridden method:

```
class Base
{
public:
    virtual ~Base() = default;
    virtual void go(int i = 2)
    {
        cout << "Base's go with i=" << i << endl;
    }
};
```

```
class Derived : public Base
{
public:
    virtual void go(int i = 7) override
    {
        cout << "Derived's go with i=" << i << endl;
    }
};
```