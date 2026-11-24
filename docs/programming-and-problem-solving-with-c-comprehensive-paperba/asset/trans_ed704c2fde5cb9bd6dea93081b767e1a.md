

```
Type identifier
             Literal values in the domain
              -------------------------
enum Animals (RODENT, CAT, DOG, BIRD, REPTILE, HORSE, BOVINE, SHEEP);
Animals inPatient;
Animals outPatient;   } Creation of two variables of type Animals
```

这里 RODENT 是一个字面量，是数据类型 Animals 中的一个值。请务必理解 RODENT 不是变量名。相反，RODENT 是可以存储到变量 inPatient 和 outPatient 中的值之一。

接下来，让我们看看可能想要对枚举类型变量执行的操作类型。

## 赋值

赋值语句

```
inPatient = DOG;
```

并不会将字符串 "DOG" 赋给 inPatient，也不会赋给名为 DOG 的变量的内容。相反，它赋予的是值 DOG，该值是数据类型 Animals 的域中的一个值。

只要存储的值是 Animals 类型，赋值就是一个有效的操作。

下面两条语句

```
inPatient = DOG;
outPatient = inPatient;
```

都是可接受的。等号右侧的每个表达式都是 Animals 类型——DOG 是 Animals 类型的字面量，而 inPatient 是 Animals 类型的变量。虽然我们知道 DOG 的底层表示是整数 2，但编译器阻止我们进行如下赋值：

```
inPatient = 2; // Not allowed
```

精确规则如下：

> 从枚举类型到整型定义了隐式类型强制转换，但从整型到枚举类型则没有。

### 将此规则应用于以下语句

```
someInt = DOG; // Valid
inPatient = 2; // Error
```

我们可以看到，第一条语句将 2 存入 someInt（因为隐式类型强制转换），但第二条语句会产生编译时错误。禁止将整数值存入 Animals 类型变量的限制，旨在防止你意外存储超出范围的值：

```
inPatient = 65; // Error
```

## 递增

假设你想要“递增” `inPatient` 中的值，使其成为域中的下一个值：

```
inPatient = inPatient + 1; // Error
```

该语句非法，原因如下。等号右侧是可以接受的，因为隐式类型强制转换允许你将 `inPatient` 与 1 相加；结果是一个 `int` 值。但赋值操作无效，因为你不能将 `int` 值存入 `inPatient`。语句

```
inPatient++; // Error
```

也是无效的，因为编译器认为它与前面的赋值语句具有相同的语义。不过，你可以通过使用显式类型转换——即类型转换——来绕过类型强制转换规则，如下所示：

```
inPatient = static_cast<Animals>(inPatient + 1); // Correct
```

当你使用类型转换时，编译器假设你知道自己在做什么，并允许此操作。

能够递增枚举类型变量在循环中非常有用。有时我们需要一个循环来处理类型域中的所有值。我们可能尝试如下 For 循环：

```
Animals patient;
for (patient=RODENT; patient <= SHEEP; patient++) // Error
```

然而，如前所述，编译器会对表达式 `patient++` 报错。要递增 patient，我们必须使用赋值表达式和类型转换：

```
for (patient=RODENT; patient <= SHEEP;
patient=static_cast<Animals>(patient + 1))
```

这里唯一需要注意的一点是，当控制流退出循环时，`patient` 的值比域中的最新值（SHEEP）大 1。如果你想在循环外使用 `patient`，必须重新为其赋一个在 `Animals` 类型适当范围内的值。

## 比较

对枚举类型值执行最常见的操作是比较。当你比较两个值时，它们的顺序由你在类型声明中列举枚举项的顺序决定。例如，表达式

```
inPatient <= BIRD
```

如果 `inPatient` 包含的值是 RODENT、CAT、DOG 或 BIRD，则其值为 true。

你也可以在 Switch 语句中使用枚举类型的值。因为 RODENT、CAT 等是字面量，它们可以出现在 case 标签中：

```
switch (inPatient)
{
    case RODENT:
    case CAT:
    case DOG:
    case BIRD: cout << "Cage ward";
               break;
    case REPTILE: cout << "Terrarium ward";
               break;
    case HORSE:
    case BOVINE:
    case SHEEP: cout << "Barn";
}
```

## 输入和输出

流 I/O 仅针对基本内置类型（int、float 等）定义，而不针对用户定义的枚举类型。枚举类型的值必须通过间接方式进行输入或输出。

要输入值，一种策略是读取一个拼写为枚举类型中某个常量的字符串。其思路是输入该字符串，并通过仅查看足够确定字符串内容的字母数量，将其转换为枚举类型中的某个字面量。

例如，兽医诊所程序可以将动物种类作为字符串读取，然后为该患者赋予 Animals 类型的某个值。猫、狗、马和羊可以通过首字母确定。牛、鸟、啮齿类和爬行类则需要检查第二个字母才能确定。以下程序片段读取表示动物名称的字符串，并将其转换为 Animals 类型中的某个值：

```
cin >> animalName;
switch (toupper(animalName.at(0)))
{
    case 'R': if (toupper(animalName.at(1)) == 'O')
              inPatient = RODENT;
          else
              inPatient = REPTILE;
          break;
    case 'C': inPatient = CAT;
              break;
    case 'D': inPatient = DOG;
              break;
    case 'B': if (toupper(animalName.at(1)) == 'I')
              inPatient = BIRD;
          else
              inPatient = BOVINE;
          break;
    case 'H': inPatient = HORSE;
              break;
    default: inPatient = SHEEP;
}
```

枚举类型的值也不能直接打印。打印是通过使用 Switch 语句来完成的，该语句打印与值对应的字符串。

```
switch (inPatient)
{
    case RODENT: cout << "Rodent";
               break;
    case CAT: cout << "Cat";
               break;
    case DOG: cout << "Dog";
               break;
    case BIRD: cout << "Bird";
               break;
    case REPTILE: cout << "Reptile";
               break;
    case HORSE: cout << "Horse";
               break;
    case BOVINE: cout << "Bovine";
               break;
    case SHEEP: cout << "Sheep";
}
```

![](img/072322c3be4443731901ac3fb2a79d1a_499_0.png)

```
case 'B': if (toupper(animalName.at(1)) == 'I')
    inPatient = BIRD;
    else
        inPatient = BOVINE;
    break;
case 'H': inPatient = HORSE;
    break;
default: inPatient = SHEEP;
}
cout << "You entered ";
switch (inPatient)
{
    case RODENT: cout << "Rodent";
        break;
    case CAT: cout << "Cat";
        break;
    case DOG: cout << "Dog";
        break;
    case BIRD: cout << "Bird";
        break;
    case REPTILE: cout << "Reptile";
        break;
    case HORSE: cout << "Horse";
        break;
    case BOVINE: cout << "Bovine";
        break;
    case SHEEP: cout << "Sheep";
}
cout << endl;
cout << " Enter the name of an animal." << endl;
cout << " Enter Quit to stop." << endl;
cin >> animalName;
}
return 0;
}
```

以下是该程序的示例输出：

![](img/072322c3be4443731901ac3fb2a79d1a_500_0.png)

```
Enter the name of an animal.
Enter Quit to stop.
Bird
You entered Bird
Enter the name of an animal.
Enter Quit to stop.
Reptile
You entered Reptile
Enter the name of an animal.
Enter Quit to stop.
Horse
You entered Horse
Enter the name of an animal.
Enter Quit to stop.
Bovine
You entered Bovine
Enter the name of an animal.
Enter Quit to stop.
Sheep
You entered Sheep
Enter the name of an animal.
Enter Quit to stop.
Quit
```

你可能会问，为什么不直接用一对字母或一个整数作为程序中每种动物的代码呢？答案是，我们使用枚举类型来使程序更具可读性；这是让代码更具自文档化的另一种方式。

## 返回函数值

到目前为止，我们一直在使用带返回值的函数来计算并返回 int、float 和 char 等内置类型的值：

```
int Factorial( int );
float CargoMoment( int );
```

C++ 允许函数返回值为任何数据类型——内置或用户定义——除了数组（我们将在后续章节中研究的数据类型，且关于从函数返回数组有特殊规则）。

在上一节中，我们编写了一个 Switch 语句，将输入字符串转换为 Animals 类型的值。现在让我们编写一个执行此任务的带返回值的函数。请注意，函数头声明返回值的数据类型为 Animals：

```
Animals StrToAnimal(string str)
{
    switch (toupper(str.at(0)))
    {
        case 'R': if (toupper(str.at(1)) == 'O')
            return RODENT;
        else
            return REPTILE;
        case 'C': return CAT;
```

