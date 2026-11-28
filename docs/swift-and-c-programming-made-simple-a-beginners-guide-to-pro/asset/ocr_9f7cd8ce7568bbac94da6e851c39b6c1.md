`setBalance()` method is provided as a public setter to control access and validation of the balance attribute.

# ### Inheritance

Inheritance is a mechanism that allows a class to inherit the properties and behaviors of another class. The class being inherited from is called the base class or parent class, while the class inheriting from it is called the derived class or child class. Inheritance promotes code reuse and allows for the creation of class hierarchies.

Here's an example of inheritance:

```
```cpp
class Shape {
public:
	virtual double calculateArea() = 0;
};

class Rectangle : public Shape {
public:
	double length;
	double width;
	double calculateArea() override {
		return length * width;
	}
}
```
```