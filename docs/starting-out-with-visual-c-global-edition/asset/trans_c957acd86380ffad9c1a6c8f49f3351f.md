

namespace Computer_Science_Student
{
    abstract class Student
    {
        // Fields
        private string _name;
        private string _id;

        // Constructor
        public Student(string name, string id)
        {
            _name = name;
            _id = id;
        }

        // Name property
        public string Name
        {
            get { return _name; }
            set { _name = value; }
        }

        // ID property
        public string ID
        {
            get { return _id; }
            set { _id = value; }
        }

        // RequiredHours property (abstract)
        public abstract double RequiredHours
        {
            get;
        }
    }
}

## 程序 10-11 计算机科学学生应用程序中 CompSciStudent.cs 文件的完整代码

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Text;
using System.Threading.Tasks;

namespace Computer_Science_Student
{
    class CompSciStudent : Student
    {
        // Constants
        private double MATH_HOURS = 20;
        private double CS_HOURS = 40;
        private double GEN_HOURS = 60;

        // Fields
        private string _academicTrack;

        // Constructor
        public CompSciStudent(string name, string id, string track)
            : base(name, id)
        {
            _academicTrack = track;
        }

        // AcademicTrack property
        public string AcademicTrack
        {
            get { return _academicTrack; }
            set { _academicTrack = value; }
        }

        // RequiredHours property
        public override double RequiredHours
        {
            get { return MATH_HOURS + CS_HOURS + GEN_HOURS; }
        }
    }
}
```

## 程序 10-12 计算机科学学生应用程序中 Form1 的完整代码

```csharp
using System;
using System.Collections.Generic;
using System.ComponentModel;
using System.Data;
using System.Drawing;
using System.Linq;
using System.Text;
using System.Threading.Tasks;
using System.Windows.Forms;

namespace Computer_Science_Student
{
    public partial class Form1 : Form
    {
        public Form1()
        {
            InitializeComponent();
        }

        private void getHoursButton_Click(object sender, EventArgs e)
        {
            // Variables to hold input
            string name, id, track;

            // Get the student's name and ID.
            name = nameTextBox.Text;
            id = idTextBox.Text;

            // Get the student's academic track.
            if (infoSystemsRadioButton.Checked)
            {
                track = "Information Systems";
            }
            else
            {
                track = "Software Engineering";
            }
            // Create a CompSciStudent object.
            CompSciStudent csStudent =
            new CompSciStudent(name, id, track);
            // Display the student's required hours.
            requiredHoursLabel.Text =
            csStudent.RequiredHours.ToString("n1");
        }

        private void exitButton_Click(object sender, EventArgs e)
        {
            // Close the form.
            this.Close();
        }
    }
}
```

## 检查点

- 10.8 抽象类的用途是什么？
- 10.9 如果一个类是抽象的，则不能对该类做什么？
- 10.10 如果一个类派生自带有抽象方法的基类，派生类必须做什么？
- 10.11 在抽象属性可以使用之前，必须对其做什么？
- 10.12 如何创建抽象只读属性？

## 关键术语

- 抽象类
- abstract 关键字
- 抽象方法
- 抽象属性
- 基类
- base 关键字
- 具体类
- 派生类
- "is a" 关系
- override 关键字
- 重写
- 多态
- 子类
- 父类
- virtual 关键字

## 复习题

### 选择题

- 1. 当一个对象是另一个对象的专用版本时，它们之间存在 ______。
   - a. “is a” 关系
   - b. 先天关联
   - c. 固有联合
   - d. 不可分割的联合

- 2. 在继承关系中，______ 是一般类。
   - a. 派生类
   - b. 基类
   - c. 依赖类
   - d. 子类

- 3. 在继承关系中，______ 是专用类。
   - a. 基类
   - b. 主类
   - c. 派生类
   - d. 父类

- 4. 基类有时也称为 ______。
   - a. 超级类
   - b. 原始类
   - c. 入门类
   - d. 父类

- 5. 派生类有时也称为 ______。
   - a. 精炼类
   - b. 子类
   - c. 子类
   - d. 新类

- 6. ______ 引用基类。
   - a. friend 关键字
   - b. this 关键字
   - c. base 关键字
   - d. class 关键字

- 7. 术语 ______ 指的是对象采取不同形式的能力。
   - a. 多实例
   - b. 通过引用
   - c. 多态
   - d. 寡头垄断

- 8. 当派生类方法与基类方法同名时，通常说派生类方法 _______ 基类方法。
   - a. 终止
   - b. 抵消
   - c. 重写
   - d. 短路

- 9. _______ 声明允许派生类重写方法。
   - a. void 关键字
   - b. protected 关键字
   - c. base 关键字
   - d. virtual 关键字

- 10. _______ 声明此方法重写基类中的方法。
   - a. override 关键字
   - b. class 关键字
   - c. virtual 关键字
   - d. base 关键字

- 11. 一个不打算被实例化，而仅用作基类的类，称为 _______。
   - a. 虚拟类
   - b. 子类
   - c. 虚类
   - d. 抽象类

- 12. 要将类声明为抽象类，在类头中使用 _______。
   - a. abstract 关键字
   - b. base 关键字
   - c. void 关键字
   - d. virtual 关键字

- 13. 普通的非抽象类有时也称为 _______。
   - a. 真实类
   - b. 模型类
   - c. 具体类
   - d. 实际类

- 14. _______ 是出现在基类中但期望在派生类中被重写的方法。
   - a. 抽象方法
   - b. 虚方法
   - c. 具体方法
   - d. 基类方法

- 15. _______ 是出现在基类中但期望在派生类中被重写的属性。
   - a. 虚属性
   - b. 具体属性
   - c. 基类属性
   - d. 抽象属性

- 16. _______ 允许基类引用变量引用派生类对象。
   - a. 多态
   - b. 继承
   - c. 泛化
   - d. 专用化

## 判断题

- 1. 属性不能被重写。
- 2. 多态允许基类类型的类变量引用基类或派生类类型的对象。
- 3. 基类中的属性不能以与方法相同的方式被重写。
- 4. 如果方法的参数是基类对象，在调用时可以向其传递派生类对象。
- 5. 尝试使用 new 运算符实例化抽象类的语句无法编译。
- 6. 不打算被实例化，而仅用作基类的类，称为具体类。
- 7. 当抽象属性出现在类中时，必须在从该类派生的任何类中对其进行重写。

## 简答题

- 1. 当基类有多个重载的参数化构造函数时，派生类如何调用其中一个参数化构造函数？
- 2. 什么是多态？在面向对象编程中如何实现？
- 3. 如何确保基类中的属性会在派生类中被重写？
- 4. 何时应该省略抽象属性的 set 访问器？
- 5. 在什么情况下会希望使用抽象类而不是基类？
- 6. 抽象类与普通类的主要区别是什么？
- 7. 抽象类是否也可以包含抽象属性？

## 算法工作台

- 1. 编写 Foodle 类定义的第一行。该类应从 Dog 类派生。
- 2. 查看以下类声明：

```csharp
class Plant
{
   public virtual void Message()
   {
      MessageBox.Show("I'm a plant.");
   }
}
class Tree : Plant
{
   public override void Message()
   {
      MessageBox.Show("I'm a tree.");
   }
}
```

