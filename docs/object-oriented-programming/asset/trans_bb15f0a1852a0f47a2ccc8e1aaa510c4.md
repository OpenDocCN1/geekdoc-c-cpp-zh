

它必须是一个逻辑名称。变量必须在程序中使用之前声明。声明变量的语法如下：

```
dataType variable;// declaring variable
```

在上述语法中，dataType 指定有效的 Java 数据类型，例如 int、byte、short、char 等。variable 可以是遵循名称命名规范的任何名称。

除了在声明语句中声明单个变量外，您还可以声明多个特定数据类型的变量。在声明语句中声明多个变量的语法如下：

```
datatype variable1, variable2,...,variableN;// declaring more than one
```

如上述语法所示，如果一次声明多个变量，它们必须用逗号 (,) 分隔。您必须始终记得用分号 (;) 终止变量声明。声明变量后，让我们现在看看如何按以下语法对其进行初始化：

```
dataType variable = val;// initializing a variable
```

在上述语法中，val 表示用于初始化变量的值。除了在声明变量时对其进行初始化外，还可以在声明之后稍后对其进行初始化。以下语法显示如何在声明后初始化变量：

```
datatype variable;
.
.
variable=val;
```

在上述语法中，变量首先被声明，然后稍后初始化。

Java 中的变量分为以下三种主要类型：

- 实例变量
- 类变量
- 局部变量

让我们在以下小节中详细讨论所有这些变量类别。

## 使用实例变量

实例变量作为类的成员在类内部声明，并在类的对象被实例化时创建。实例变量与对象相关联，每个对象可以有不同的值。为每个对象的实例变量分配独立的内存空间。只要关联的对象可用，实例变量在程序中即可用。一旦关联的对象超出作用域，关联的实例变量将不再可访问。以下代码片段声明实例变量：

```
class InstanceVar {
int var1;
.
.
}
```

```
public static void main(String arr[]) {
   InstanceVar obj1=new InstanceVar();
   InstanceVar obj2=new InstanceVar();
}
```

在上述代码片段中，var1 变量是实例变量。当 obj1 和 obj2 对象被实例化时，为每个对象的 var1 分配独立的内存空间。让我们在下一小节中了解类变量。

## 使用类变量

类变量也作为类的成员在类内部声明，但使用 static 关键字。类变量与类相关联，该类的所有对象只分配一个内存空间。换句话说，该类的所有对象共享类变量的相同值。只要关联的类存在，类变量在程序中即可用。以下代码片段声明类变量：

```
class Classvar {
   int var1;
   static int var2;
   .
   .
   public static void main(String arr[]) {
      Classvar obj1=new Classvar();
      Classvar obj2=new Classvar();
   }
}
```

在上述代码片段中，var1 是实例变量，而 var2 是类变量，因为它使用 static 关键字声明。图 1 显示了实例变量和类变量之间的区别：

![](img/f9857ae7ef08568f471b41c07cb64954_212_0.png)

图 1：实例变量和类变量的区别

在图 1 中，var1 变量为 obj1 和 obj2 分配独立的内存空间，而 var2 变量为两个对象分配单个内存空间。obj1 和 obj2 对象各自拥有 var1 实例变量的独立副本，而两个对象共享 var2 类变量的同一副本。

让我们在下一小节中讨论局部变量。

## 学习局部变量

除了声明实例变量和类变量外，您还可以在类中声明局部变量。局部变量在块或方法内部声明。在块或方法中声明的局部变量仅对该块或方法可见。它不能在块或方法外部访问。局部变量在其声明块或方法执行期间保持活动状态。以下代码片段在 method() 方法内部声明局部变量。

```
class LocalVar {
    int var1;
    static int var2;
    .
    void method1() {
        int lc1var=10;
        .
    }
}
```

在上述代码片段中，lc1var 变量在 method1() 方法内部声明。lc1var 变量只能在 method1() 方法内部使用。同样，局部变量也可以在由左大括号 { 和右大括号 } 定义的块内部声明。在块内部声明的变量仅在该程序块内可见。以下代码片段在程序块内部声明局部变量：

```
class LocalVar {
    int var1;
    static int var2;
    .
    {
        int localvar=10;
        .
    }
}
```

在上述代码片段中，localvar 变量是在程序块内部声明的局部变量。localvar 变量在其声明块之外不可访问。除了单个块外，您的程序中还可以有嵌套块。这些嵌套块可以有自己的局部变量声明。在嵌套块的情况下，您不得在内部块中声明与外部块中声明的变量名相同的局部变量。以下代码片段显示如何在嵌套块中声明变量：

```
class LocalVar {
    int var1;
    static int var2;
    .
    {
        int localvar=10;
        .
    }
}
```

```
{
    char grade='A';
    .
    .
    {
    int roll=1;
    .
    }
    }
}
```

在上述代码片段中，localvar、grade 和 roll 局部变量在嵌套程序块中声明。在外部块中声明的局部变量（localvar）在内部块内可访问，而内部块中的变量（grade、roll）在外部块内不可访问。

让我们在下一节中讨论字面量。

## 3.5 使用字面量

在 Java 程序中，您可以将字面量值赋给变量。字面量是指可根据程序要求更改的常量值。Java 程序中原始数据类型值的源代码表示称为原始字面量。这些原始字面量可以是程序中使用的整数、浮点数、布尔值或字符。原始字面量的一些示例如下：

| 值 | 说明 |
|---|---|
| 24 | //int 字面量 |
| 124.543 | // double 字面量 |
| true | // 布尔字面量 |
| 'v' | // 字符字面量 |

在上述示例中，24 是整数值，124.543 是浮点数，true 是布尔字面量，v 是字符值。现在，让我们详细讨论以下字面量：

- 整型字面量
- 浮点型字面量
- 布尔型字面量
- 字符型字面量
- 字符串字面量

## 整型字面量

根据程序要求，整数可以采用以下三种表示形式：

- 十进制（基数 10）
- 八进制（基数 8）
- 十六进制（基数 16）

### 十进制字面量

十进制字面量常用于表示现实生活中的数字。它们的基数为 10，并使用 0 到 9 之间的数字来表示所有数字。与其他整数表示形式相比，整数的十进制表示不使用任何前缀。列表 1 显示十进制字面量的表示（您可以在 code/chapter 3 文件夹的 CD 中找到 DecimalRep.java 文件）：

### 列表 1：演示十进制表示

```
class DecimalRep {
public static void main(String args[]) {
int sixteen=16;
System.out.println("Decimal Sixteen="+sixteen);
}
}
```

在列表 1 中，整数值 (16) 以十进制表示法表示，并赋给 int 类型变量 sixteen。这里，您可以注意到 (16) 后未使用任何前缀；但是，在八进制和十六进制字面量的情况下，会使用前缀。图 2 显示 DecimalRep 类的输出：

![](img/f9857ae7ef08568f471b41c07cb64954_215_0.png)

### 图 2：执行 DecimalRep 类

### 八进制字面量

表示整数的另一种方式是八进制表示，其基数为 8。它仅使用 8 个数字（从 0 到 7）来表示所有数字。在 Java 中，八进制数前带有前缀 0（零），用于通知编译器该数以八进制形式表示。列表 2 显示八进制字面量的表示（您可以在 code/chapter 3 文件夹的 CD 中找到 OctalRep.java 文件）：

### 列表 2：八进制表示

```
class OctalRep {
public static void main(String args[]) {
int five=05; // value of five is equal to decimal 5
int eight=010; // value of eight is equal to decimal 8
int ten=012; // value of ten is equal to decimal 10
System.out.println("octal value 012 is equivalent to "+ten+" in decimal");
}
}
```

在列表 2 中，five、eight 和 ten 是整数变量，正在被赋予八进制字面量。请注意所有八进制数中的前缀 0（零），它通知 JVM 所赋值的数以八进制表示。图 3 显示 OctalRep 类的编译和执行：

