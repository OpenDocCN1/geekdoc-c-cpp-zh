

注意：假设类 C 是类 B 的子类，且类 B 是类 A 的子类。那么，类 A 的引用变量可以指向类 B 的对象，也可以指向类 C 的对象。因此，超类的引用变量可以指向其任何后代类的对象。

在类层次结构中，多个方法可能具有相同的名称和相同的形式参数列表。此外，类的引用变量可以引用其自身类的对象或其子类的对象。因此，引用变量可以调用，即执行，其自身类或其子类的方法。绑定是指将方法定义与其调用关联起来，即确定执行哪个方法定义。在 _早期绑定_ 中，方法定义在代码编译时与其调用关联。在 _晚期绑定_ 中，方法定义在方法调用时（即执行方法时）与其调用关联。除少数（特殊）情况外（参见示例 10-5 之后的说明），Java 对所有方法都使用晚期绑定。此外，术语 **多态** 是指将多个（潜在）含义与相同的方法名称关联起来。在 Java 中，多态是通过晚期绑定实现的。

引用变量 name 或 nameRef 可以指向类 Person 或类 PartTimeEmployee 的任何对象。通俗地说，我们说这些引用变量具有多种形式，即它们是 **多态引用** 变量。它们可以引用其自身类的对象，也可以引用从其类继承的子类的对象。

以下示例进一步说明多态。

### 示例 10-5

```java
public class RectangleFigure
{
    private double length;
    private double width;

    public RectangleFigure()
    {
        length = 0;
        width = 0;
    }

    public RectangleFigure(double l, double w)
    {
        setDimension(l, w);
    }

    public void setDimension(double l, double w)
    {
        if (l >= 0)
            length = l;
        else
            length = 0;
        if (w >= 0)
            width = w;
        else
            width = 0;
    }

    public double getLength()
    {
        return length;
    }

    public double getWidth()
    {
        return width;
    }

    public double area()
    {
        return length * width;
    }

    public double perimeter()
    {
        return 2 * (length + width);
    }

    public String toString()
    {
        return ("Length = " + length
            + ", Width = " + width + "\n"
            + "Area = " + area());
    }
}
```

请注意，类 RectangleFigure 的定义与先前给出的类 Rectangle 的定义相似。类 RectangleFigure 的方法 toString 除了返回长度和宽度外，还打印矩形的面积。

```java
public class BoxFigure extends RectangleFigure
{
    private double height;

    public BoxFigure()
    {
        super();
        height = 0;
    }

    public BoxFigure(double l, double w, double h)
    {
        super(l, w);
        if (h >= 0)
            height = h;
        else
            height = 0;
    }

    public void setDimension(double l, double w, double h)
    {
        super.setDimension(l, w);
        if (h >= 0)
            height = h;
        else
            height = 0;
    }

    public double getHeight()
    {
        return height;
    }

    public double area()
    {
        return 2 * (getLength() * getWidth()
            + getLength() * height
            + getWidth() * height);
    }

    public double volume()
    {
        return super.area() * height;
    }

    public String toString()
    {
        return ("Length = " + getLength()
            + ", Width = " + getWidth()
            + ", Height = " + height
            + "\n"
            + "Surface Area = " + area()
            + ", Volume = " + volume());
    }
}
```

请注意，类 BoxFigure 派生自类 RectangleFigure。类 BoxFigure 的定义与先前给出的类 Box 的定义相似。类 BoxFigure 的方法 toString 除了返回长度、宽度和高度外，还返回盒子的表面积和体积。

请考虑以下应用程序：

```java
// This program illustrates how polymorphic reference variables
// work.

public class Polymorphism       //Line 1
{                               //Line 2
   public static void main(String[] args)  //Line 3
   {                           //Line 4
      RectangleFigure rectangle, shapeRef;  //Line 5

      BoxFigure box;            //Line 6

      rectangle = new RectangleFigure(8, 5); //Line 7
      box = new BoxFigure(10, 7, 3);         //Line 8

      shapeRef = rectangle;     //Line 9
      System.out.println("Line 10: Rectangle:\n"
         + shapeRef);           //Line 10
      System.out.println();     //Line 11

      shapeRef = box;           //Line 12
      System.out.println("Line 13: Box:\n"
         + shapeRef);           //Line 13
      System.out.println();     //Line 14
   } //end main                  //Line 15
}                               //Line 16
```

### 示例运行：

第 10 行：矩形：
长度 = 8.0；宽度 = 5.0
面积 = 40.0

第 13 行：盒子：
长度 = 10.0；宽度 = 7.0；高度 = 3.0
表面积 = 242.0；体积 = 210.0

在前面的程序中，shapeRef 是 RectangleFigure 类型的引用变量。因为类 BoxFigure 派生自类 RectangleFigure，引用变量 shapeRef 可以指向类 RectangleFigure 的对象，也可以指向类 BoxFigure 的对象。

第 7 行的语句实例化一个 RectangleFigure 对象，并将该对象的地址存储在引用变量 rectangle 中。同样，第 8 行的语句实例化一个 BoxFigure 对象，并将该对象的地址存储在引用变量 box 中。

第 9 行的语句执行后，shapeRef 指向对象 rectangle。第 10 行的语句执行方法 toString。因为 shapeRef 指向类 RectangleFigure 的对象，所以执行类 RectangleFigure 的方法 toString。当类 RectangleFigure 的方法 toString 执行时，它也执行类 RectangleFigure 的方法 area。

第 12 行的语句执行后，`shapeRef` 指向对象 `box`。第 13 行的语句执行方法 `toString`。因为 `shapeRef` 指向类 `BoxFigure` 的对象，所以执行类 `BoxFigure` 的方法 `toString`。当类 `BoxFigure` 的方法 `toString` 执行时，它也执行方法 `area`。在这种情况下，执行类 `BoxFigure` 的方法 `area`，它输出盒子的表面积。

如果 `class` 的方法被声明为 final，则不能在派生类中用新定义对其进行重写。你通过使用关键字 `final` 将类的方法声明为 final。例如，以下方法是 final：

```java
public final void doSomeThing()
{
    //...
}
```

同样，你也可以使用关键字 `final` 将 `class` 声明为 final。如果类被声明为 final，则没有其他 `class` 可以从此 `class` 派生；也就是说，它不能是任何其他类的超类。

Java 对标记为 `private`、`final` 或 `static` 的方法 _不_ 使用晚期绑定。

如上所述，超类类型的引用变量可以指向其子类的对象。但是，你不能自动将超类对象视为子类对象。换句话说，你 _不能_ 自动使子类类型的引用变量指向其超类的对象。

假设 `supRef` 是超类类型的引用变量。此外，假设 `supRef` 指向其子类的对象。你可以对 `supRef` 使用适当的强制转换运算符，并使子类的引用变量指向该对象。另一方面，如果 `supRef` 不指向子类对象，而你对 `supRef` 使用强制转换运算符来使子类的引用变量指向该对象，那么 Java 将抛出 `ClassCastException`——指示不允许 `class` 强制转换。

假设 `name`、`nameRef`、`employee` 和 `employeeRef` 如本节开头所声明，即：

```java
Person name, nameRef;                    //Line 1
PartTimeEmployee employee, employeeRef;  //Line 2
name = new Person("John", "Blair");      //Line 3
employee = new PartTimeEmployee("Susan", "Johnson",
                                  12.50, 45); //Line 4
nameRef = employee;                      //Line 5
```

现在考虑以下语句：

```java
employeeRef = (PartTimeEmployee) name;    //Illegal
```

