

- 1. 向 javac 编译器提供 `-classpath` 选项，或
- 2. 设置 `CLASSPATH` 环境变量（一种你定义且操作系统维护的特殊变量，以便应用程序可以在指定位置搜索类）。

有关 classpath 的更多信息，请访问 download.oracle.com/javase/6/docs/technotes/tools/windows.html#classpath。标题为“常规信息”的部分包含有关为 UNIX/Linux 和 Windows 设置 classpath 的信息。

> **常见编程错误 8.12**
> 指定显式 classpath 会从 classpath 中删除当前目录。这会阻止当前目录中的类（包括当前目录中的包）正确加载。如果必须从当前目录加载类，请在 classpath 中包含一个点 (.) 以指定当前目录。

> **软件工程观察 8.11**
> 一般来说，使用编译器的 -classpath 选项，而不是 CLASSPATH 环境变量，来指定程序的 classpath 是更好的做法。这样每个应用程序都可以有自己的 classpath。

> **错误预防提示 8.5**
> 使用 CLASSPATH 环境变量指定 classpath 可能会导致使用同一包不同版本的程序出现微妙且难以定位的错误。

对于图 8.15–8.16，我们未指定显式 classpath。因此，要从本示例中定位 com.deitel.jhtp.ch08 包中的类，类加载器会在当前目录中查找包的第一个名称——com，然后浏览目录结构。目录 com 包含子目录 deitel，deitel 包含子目录 jhtp，jhtp 包含子目录 ch08。在 ch08 目录中是文件 Time1.class，类加载器会加载该文件，以确保类在我们的程序中被正确使用。

### 在执行应用程序时指定 Classpath

执行应用程序时，JVM 必须能够定位该应用程序中使用的类的 .class 文件。与编译器类似，java 命令使用一个类加载器，该加载器先搜索标准类和扩展类，然后搜索 classpath（默认为当前目录）。可以通过使用针对编译器讨论的任一技术来显式指定 classpath。与编译器一样，最好通过命令行 JVM 选项来指定单个程序的 classpath。你可以通过 java 命令的 -classpath 或 -cp 命令行选项来指定 classpath，后跟目录或存档文件列表，在 Microsoft Windows 上用分号 (;) 分隔，在 UNIX/Linux/Mac OS X 上用冒号 (:) 分隔。同样，如果类必须从当前目录加载，请务必在 classpath 中包含一个点 (.) 以指定当前目录。

## 8.15 包访问权

在类中声明方法或变量时，如果未指定访问修饰符（public、protected 或 private——我们在第 9 章讨论 protected），则该方法或变量被视为具有包访问权。在仅包含一个类声明的程序中，这没有特定影响。但是，如果程序使用同一包中的多个类（即一组相关类），这些类可以通过对适当类的对象的引用直接访问彼此的包访问成员，或者在静态成员的情况下，通过类名访问。包访问权很少使用。

图 8.17 中的应用程序演示了包访问权。该应用程序在一个源代码文件中包含两个类——PackageDataTest 应用程序类（第 5–21 行）和 PackageData 类（第 24–41 行）。编译此程序时，编译器会生成两个独立的 .class 文件——PackageDataTest.class 和 PackageData.class。编译器将这两个 .class 文件放在同一目录中，因此这些类被视为同一包的一部分。因此，类 PackageDataTest 可以修改 PackageData 对象的包访问数据。你也可以将类 PackageData（第 24–41 行）放在单独的源代码文件中。只要两个类在磁盘的同一目录中编译，包访问关系仍然有效。

```
1 // Fig. 8.17: PackageDataTest.java
2 // Package-access members of a class are accessible by other classes
3 // in the same package.
4
5 public class PackageDataTest
6 {
7 public static void main( String[] args )
8 {
9 PackageData packageData = new PackageData();
10
11 // output String representation of packageData
12 System.out.printf( "After instantiation:%n%s%n", packageData );
13
14 // change package access data in packageData object
15 packageData.number = 77;
16 packageData.string = "Goodbye";
17
18 // output String representation of packageData
19 System.out.printf( "%nAfter changing values:%n%s%n", packageData );
20 } // end main
21 } // end class PackageDataTest
22
23 // class with package access instance variables
24 class PackageData
25 {
26 int number; // package-access instance variable
27 String string; // package-access instance variable
28
29 // constructor
30 public PackageData()
31 {
32 number = 0;
33 string = "Hello";
34 } // end PackageData constructor
35 } // end PackageData
```

图 8.17 | 类的包访问成员可被同一包中的其他类访问。（第 1 部分，共 2 部分。）

```
// return PackageData object String representation
public String toString()
{
   return String.format( "number: %d; string: %s", number, string );
} // end method toString
} // end class PackageData
```

After instantiation:
number: 0; string: Hello
After changing values:
number: 77; string: Goodbye

图 8.17 | 类的包访问成员可被同一包中的其他类访问。（第 2 部分，共 2 部分。）

在 PackageData 类声明中，第 26–27 行声明了没有访问修饰符的实例变量 number 和 string——因此，这些是包访问实例变量。PackageDataTest 应用程序的 main 方法创建 PackageData 类的一个实例（第 9 行）以演示直接修改 PackageData 实例变量的能力（如第 15–16 行所示）。修改结果可以在输出窗口中看到。

## 8.16（可选）GUI 和图形案例研究：使用带有 Graphics 的对象

到目前为止，你所见到的大多数图形在每次程序执行时都不会改变。第 6.13 节中的练习 6.2 要求你创建一个随机生成形状和颜色的程序。在那个练习中，每次系统调用 paintComponent 来重绘面板时，绘图都会发生变化。为了创建一个更一致的绘图，使其每次绘制时都保持相同，我们必须存储有关显示形状的信息，以便每次系统调用 paintComponent 时都能重现它们。为此，我们将创建一组存储每个形状信息的形状类。我们将通过允许这些类的对象使用 Graphics 对象自行绘制，使这些类变得“智能”。

### 类 MyLine

图 8.18 声明了类 MyLine，该类具有所有这些功能。类 MyLine 导入 Color 和 Graphics（第 3–4 行）。第 8–11 行声明了绘制线条所需的坐标的实例变量，第 12 行声明了存储线条颜色的实例变量。第 15–22 行的构造函数接受五个参数，每个参数对应它初始化的一个实例变量。第 25–29 行的 draw 方法需要一个 Graphics 对象，并使用它在正确的颜色和正确的坐标处绘制线条。

```
// Fig. 8.18: MyLine.java
// MyLine class represents a line.
import java.awt.Color;
import java.awt.Graphics;
```

图 8.18 | 类 MyLine 表示一条线。（第 1 部分，共 2 部分。）

```
5 public class MyLine
6 {
7 private int x1; // x-coordinate of first endpoint
8 private int y1; // y-coordinate of first endpoint
9 private int x2; // x-coordinate of second endpoint
10 private int y2; // y-coordinate of second endpoint
11 private Color myColor; // color of this shape
12
13 // constructor with input values
14 public MyLine( int x1, int y1, int x2, int y2, Color color )
15 {
16 this.x1 = x1; // set x-coordinate of first endpoint
17 this.y1 = y1; // set y-coordinate of first endpoint
18 this.x2 = x2; // set x-coordinate of second endpoint
19 this.y2 = y2; // set y-coordinate of second endpoint
20 myColor = color; // set the color
21 } // end MyLine constructor
22
23 // Draw the line in the specified color
24 public void draw( Graphics g )
25 {
26 g.setColor( myColor );
27 g.drawLine( x1, y1, x2, y2 );
28 } // end method draw
29
30 } // end class MyLine
```

图 8.18 | 类 MyLine 表示一条线。（第 2 部分，共 2 部分。）

### 类 DrawPanel

在图 8.19 中，我们声明类 DrawPanel，该类将生成类 MyLine 的随机对象。第 12 行声明一个 MyLine 数组以存储要绘制的线条。在构造函数内部（第 15–37 行），第 17 行将背景颜色设置为 Color.WHITE。第 19 行创建长度在 5 到 9 之间随机的数组。第 22–36 行的循环为数组中的每个元素创建一个新的 MyLine。第 25–28 行为每条线的端点生成随机坐标，第 31–32 行为线条生成随机颜色。第 35 行使用随机生成的值创建一个新的 MyLine 对象并将其存储在数组中。方法 paintComponent 使用增强 for 语句（第 45–46 行）遍历数组 lines 中的 MyLine 对象。每次迭代都会调用当前 MyLine 对象的 draw 方法，并将其传递给用于在面板上绘图的 Graphics 对象。

```
1 // Fig. 8.19: DrawPanel.java
2 // Program that uses class MyLine
3 // to draw random lines.
4
5 import java.awt.Color;
6 import java.awt.Graphics;
7 import java.util.Random;
8 import javax.swing.JPanel;
```

图 8.19 | 创建随机 MyLine 对象。（第 1 部分，共 2 部分。）

