```
class Rectangle : public Shape {
public:
    double length;
    double width;

    double calculateArea() override {
        return length * width;
    }
};
```

```
class Circle : public Shape {
public:
    double radius;

    double calculateArea() override {
        return 3.14 * radius * radius;
    }
};
```

```
void printArea(Shape* shape) {
    std::cout << "Area: " << shape->calculateArea() << std::endl;
}
```