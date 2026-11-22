

### Q5. 考虑以下代码片段：

```
for(int i=1; i<10; i=i+2) {
System.out.print(i+" ");
}
```

以下哪项是正确的输出？

- A. 1 2 3 4 5 6 7 8 9 10
- B. 1 3 5 7 9 10
- C. 1 3 5 7 9
- D. 2 4 6 8 10

答：选项 C 正确。

### Q6. 以下哪条语句用于根据某些条件退出循环？

- A. continue
- B. break
- C. default
- D. return

答：选项 B 正确。

### Q7. 以下哪种控制流语句在 Java 中不可用？

- A. switch
- B. if
- C. goto
- D. if-else

答：选项 C 正确。

### Q8. 考虑以下代码片段：

```
int i=5;
do
{
System.out.println(i);
}while(i>5);
```

以下哪项是前面代码片段的正确输出？

- A. 5 6
- B. 5
- C. 不会显示任何内容
- D. 5 6 7... 直到无穷大

答：选项 B 正确。

## 简答题

### Q1. while 循环和 do-while 循环的主要区别是什么？

答：while 循环和 do-while 循环都会重复执行一段代码，直到指定条件变为假。while 和 do-while 循环的基本区别在于：在 while 循环中，指定条件在开始时检查；而在 do-while 循环中，指定条件在封闭语句执行后检查。在 while 循环中，如果条件返回假，循环内的代码可能一次都不会执行。而在 do-while 循环中，循环至少会执行一次，因为条件在循环末尾验证。

### Q2. 简要解释 for-each 循环。

答：for-each 循环专门用于处理集合的元素。集合由一组元素表示。for-each 循环为集合中的每个元素重复执行一组语句。它执行的次数等于集合中元素的数量。

### Q3. 介绍 Java 支持的运算符类型？

答：运算符是一个符号，允许程序员对数据和变量执行某些算术或逻辑操作。Java 支持以下运算符：

- 算术运算符
- 算术赋值运算符
- 关系运算符
- 布尔逻辑运算符
- 自增和自减运算符
- 条件运算符
- 位运算符
- 特殊运算符（instanceof 和点）

### Q4. 解释算术赋值运算符。

答：等号（=）符号称为赋值运算符。赋值（=）运算符用于将值存储或赋给变量。例如，在表达式 i=10 中，你正在将值 10 赋给变量 i。请记住，在表达式 i=10 中，你并不是将变量 i 与 10 进行比较，而是将值 10 赋给变量 i。
在 Java 中，赋值运算符有两种用法：简单赋值和复合赋值。在简单赋值中，你使用等号（=）运算符将值赋给变量。以下代码片段显示了简单赋值的示例：
```
x = 10; //x stores 10
x = x + 10; //x stores 20
x = x + 5 * 15; //x stores 95
```

### Q5. 什么是后缀和前缀表示法？

答：自增和自减运算符有两种用法：可以在操作数之前或之后使用。根据这些运算符的位置，可以将其分类为前缀或后缀。前缀和后缀表示法的区别在于：在前缀表示法中，操作数的值在赋给另一个变量之前递增或递减；而在后缀表示法中，操作数的值在赋给另一个变量之后递增或递减。

### Q6. 解释右移运算符。

答：右移运算符 >> 将位向右移动指定的位数。移动应发生的位数取决于运算符后给出的值。向右移动 >> 时，丢失的位将用之前的最左位填充。

要更清楚地理解右移运算符，让我们看一个示例：
考虑数字 78，其二进制等效为：

```
00000000 00000000 00000000 01001110
```

将其向右移动 >> 2 次，得到的输出为：

```
00000000 00000000 00000000 00010011 ( = 19 )
```

### Q7. 介绍 Java 支持的特殊运算符。

答：Java 中的特殊运算符包括 instanceof 运算符和点运算符。instanceof 运算符是一个二元运算符，用于检查对象是否为特定类型（其中，类型可以是类、接口或数组）。它仅用于对象引用变量。使用 instanceof 运算符的语法如下：

```
<objectReference> instanceof <XxxType>
```

在上述语法中，instanceof 运算符的左操作数是对象引用，必须是类的实例（或者说是对象），而右操作数（XxxType）可以是类、接口或数组类型。如果左侧提到的对象是该运算符右侧提到的类型的实例，则 instanceof 运算符返回 true；否则，它（instanceof 运算符）返回 false。除了 instanceof 运算符外，在 Java 中你还使用点（.）运算符，如以下代码片段所示：

```
x;
x.go();
```

在上述代码片段中，X 类的 x 实例后跟一个点（.）运算符，以调用 X 类的方法。

### Q8. 关于选择语句的简要说明。

答：顾名思义，选择语句会在计算条件表达式并选择要执行的代码后，导致程序执行一段代码。如果条件表达式为真，则执行相应的代码块；如果为假，则跳过相应的代码块。Java 中可用的选择语句如下：

- if 语句
- if-else 语句
- switch 语句

### Q9. 你对 break 语句有什么理解？

答：break 语句的重要目的之一是退出 switch 语句。有时，你需要在整个循环执行完之前跳出循环。break 语句允许我们在循环完全执行之前退出循环。该语句以简单的 break 关键字后跟分号的形式编写。

## 调试练习

### Q1. 以下程序的输出将是什么？

```
class Test1 {
public static void main(String[] args) {
int mark=10;
if(mark<10) {
System.out.println("you are fail");
}
else
System.out.println("you are pass");
}
}
```

答：编译并执行上述程序后，输出将显示 "you are pass"。这是因为 mark 变量初始化为 10，if 的布尔表达式检查它是否小于 10。该条件为假，因此 if 块内的语句不执行，而是执行 else 块内的语句。

### Q2. 必须对以下程序进行什么修改以避免编译错误？

```
class Test2 {
int roll1;
public static void main(String[] args) {
obj=new Question7();
System.out.println(obj.roll);
}
}
```

答：编译上述程序时，在第 6 行发生错误，如下所示：

```
obj=new Question7();
```

此错误的原因是 obj 引用未声明却被用于保存对象。在使用之前，需要声明 Question7 类的 obj 引用变量。修改后的程序如下：

```
class Test2 {
int roll1;
public static void main(String[] args){
Question7 obj;
obj=new Question7();
System.out.println(obj.roll);
}
}
```

### Q3. 以下程序的输出将是什么？

```java
public class Test3 {
public static void main(String args[]) {
char country='I';
switch(country) {
   case 'b': System.out.println("you are in Brazil");
   break;
   case 'n': System.out.println("You are in Newzealand");
   break;
   case 'i': System.out.println("You are in India");
   break;
   default: System.out.println("You are nowhere");
}
}
}
```

答：编译并执行上述程序时，将显示 "You are in India" 作为输出。

### Q4. 以下程序的输出将是什么？

```java
class Test4 {
   public static void main(String args[]) {
      int i=10;
      do {
         System.out.print(i++ +" ");
      }while(i<15);
   }
}
```

答：编译并执行上述程序时，将显示 10 11 12 13 14 作为输出。

### Q5. 以下程序的输出将是什么？

```java
class Test5 {
   public static void main(String args[]) {
      int i;
      for(i=1; i<=5; i++) {
         System.out.print(i+" ");
      }
   }
}
```

答：编译并执行上述程序时，将显示 1 2 3 4 作为输出。

### Q6. 以下程序的输出将是什么？

```java
class Test6 {
   public static void main(String[] args) {
      int j = 0;
      while(true){
         j=j+2;
         if(j==10) {
            break;
         }
         System.out.print(j+" ");
      }
   }
}
```

