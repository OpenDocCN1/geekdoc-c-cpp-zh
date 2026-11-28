

static double calculateArea(double radius) {
    return PI * radius * radius;
}
};
...

在此示例中，`PI` 是 `Circle` 类的静态成员。它由该类的所有对象共享，并可以使用类名（`Circle::PI`）访问。`calculateArea()` 方法也被声明为静态，并可以使用类名（`Circle::calculateArea()`）调用。

### 友元函数

友元函数是不是类成员但可以访问其私有和受保护成员的函数。可以在类内部将其声明为友元，以授予特殊访问权限。

```cpp
class Rectangle {
private:
    double length;
    double width;

public:
    Rectangle(double len, double wid) {
        length = len;
        width = wid;
    }

    friend double calculateDiagonal(const Rectangle& rect);
};

double calculateDiagonal(const Rectangle& rect) {
    return std::sqrt(rect.length * rect.length + rect.width * rect.width);
}
```

在此示例中，`calculateDiagonal()` 函数被声明为 `Rectangle` 类的友元。它可以访问 `Rectangle` 对象的私有属性，从而计算对角线长度。

## 结论

在本章中，我们探讨了 C++ 中的类和对象。类充当定义对象属性和行为的蓝图或模板。对象是类的实例，具有自己的状态和行为。我们学习了如何声明和定义类、创建对象、访问类成员以及使用构造函数和析构函数。

我们还讨论了封装和数据隐藏，它们通过 getter 和 setter 促进数据安全和受控访问。此外，我们探讨了静态成员，它们由类的所有实例共享，以及友元函数，它们可以特殊访问类的私有和受保护成员。

通过掌握类和对象，你可以设计和实现结构良好且可重用的代码，促进代码的模块化和可维护性。

在下一章中，我们将深入探讨更高级的主题，包括继承、多态和抽象。请继续关注，我们将扩展对 C++ 中面向对象编程的理解。

# 第 11 章：继承和多态

继承和多态是面向对象编程（OOP）的两个基本概念。它们允许代码重用、可扩展性，并能够通过共同接口处理不同类型的对象。在本章中，我们将探讨 C++ 中的继承和多态。

## 继承

继承是一种机制，允许一个类从另一个类继承属性（属性和方法）。被继承的类称为基类或父类，继承它的类称为派生类或子类。

### 基类和派生类

要建立继承关系，我们使用 `class` 关键字，后跟派生类名称、冒号和访问说明符（`public`、`protected` 或 `private`），再后跟基类。以下是一个示例：

```cpp
class Shape {
protected:
    int width;
    int height;

public:
    Shape(int w, int h) {
        width = w;
        height = h;
    }

    int calculateArea() {
        return width * height;
    }
};

class Rectangle : public Shape {
public:
    Rectangle(int w, int h) : Shape(w, h) {
        // Constructor body
    }
};
...
```

在此示例中，我们有一个基类 `Shape`，具有属性 `width` 和 `height` 以及方法 `calculateArea()`。派生类 `Rectangle` 使用 `public` 访问说明符从 `Shape` 继承。`Rectangle` 的构造函数使用初始化列表调用 `Shape` 的构造函数。

## 继承中的访问说明符

继承引入了三个访问说明符：`public`、`protected` 和 `private`。这些说明符决定了派生类中继承成员的可访问性：

- `public`：继承的成员在派生类中作为公共成员可访问。
- `protected`：继承的成员在派生类中作为受保护成员可访问。
- `private`：继承的成员在派生类中不可访问。

访问说明符的选择取决于所需的封装和数据隐藏级别。

## 多态

多态是不同类的对象能够被视为共同基类对象的能力。它允许我们编写可以处理不同类型对象的代码，而不需要知道它们的具体类型。

## 指向基类的指针和引用

多态通常通过指向基类的指针或引用来实现。以下是一个示例：

```cpp
Shape* shapePtr;
Shape& shapeRef;

Rectangle rect(5, 3);
Circle circle(4);

shapePtr = &rect;
shapeRef = circle;

int area = shapePtr->calculateArea();
```

在此示例中，我们声明了类型为 `Shape` 的指针 `shapePtr` 和引用 `shapeRef`。然后我们创建派生类 `Rectangle` 和 `Circle` 的对象。我们可以将 `Rectangle` 对象的地址赋给 `shapePtr`，并将 `Circle` 对象赋给 `shapeRef`。我们可以使用指针 `shapePtr` 调用 `calculateArea()` 方法，这展示了多态行为。

### 虚函数

要启用多态，我们在基类中使用虚函数。虚函数在基类中使用 `virtual` 关键字声明，并可以在派生类中被重写。以下是一个示例：

```cpp
class Shape {
public:
    virtual int calculateArea() {
        return 0;
    }
};

class Rectangle : public Shape {
public:
    int calculateArea() override {
        return width * height;
    }
};

class Circle : public Shape {
public:
    int calculateArea() override {
        return 3.14 * radius * radius;
    }
};
```

在此示例中，`Shape` 类声明了虚函数 `calculateArea()`。派生类 `Rectangle` 和 `Circle` 重写此方法以提供其特定实现。当通过基类的指针或引用调用该方法时，将调用相应的派生类实现。

## 纯虚函数

纯虚函数是在基类中没有实现的虚函数。它使用 `virtual` 关键字后跟 `= 0` 声明。纯虚函数使基类成为抽象类，派生类必须重写它们。以下是一个示例：

```cpp
class Shape {
public:
    virtual int calculateArea() = 0;
};
```

在此示例中，`Shape` 类声明了纯虚函数 `calculateArea()`。由于它没有实现，我们无法创建 `Shape` 类的对象。但是，我们可以创建派生类的对象并使用该方法的特定实现。

## 结论

继承和多态是面向对象编程的强大功能。继承允许我们基于现有类创建新类，促进代码重用和可扩展性。多态使不同类型的对象能够被视为共同基类的对象，提供灵活性和抽象性。

通过利用继承和多态，我们可以设计和实现更模块化、可维护和灵活的代码。它们是面向对象编程的基本概念，在构建复杂软件系统中起着至关重要的作用。

# 第 12 章：文件处理

在本章中，我们将探讨 C++ 中的文件处理。文件处理允许我们从文件读取数据、向文件写入数据以及操作文件。文件为数据提供持久存储介质，使我们能够存储超出程序执行生命周期的信息。

## 打开和关闭文件

要执行文件操作，我们需要先打开文件。C++ 提供了 `fstream` 库，其中包含用于读取和写入文件的 `ifstream` 和 `ofstream` 类。以下是一个示例：

```cpp
#include <fstream>

int main() {
    std::ofstream outputFile;
    outputFile.open("example.txt"); // Open a file for writing

    // File operations

    outputFile.close(); // Close the file
}
```

