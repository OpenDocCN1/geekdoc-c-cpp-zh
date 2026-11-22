
从网站下载大型对象。对象越小，通过网络、电缆或电话线将其发送给另一个用户的速度就越快。

当你将字段声明为位字段时，字段类型必须是 `int` 或 `unsigned int`。当字段为 `type int` 时，它可以保存正数和负数——最左边的位保留用于保存符号，其他七位表示值。当字段为 `unsigned int` 类型时，则必须为正数，因为没有位保留用于符号，所有八位都用于存储值。在存储位字段时使用 `unsigned int` 的优势在于，当不需要位用于符号时，可以存储更多数据。你有两种方式将字段声明为无符号 `int`——可以使用类型名 `unsigned int`，或者直接使用 `unsigned`，编译器将其解释为 `unsigned int`。

当你声明位字段时，可以像为普通非位字段赋值一样为其赋值。也就是说，你可以使用保存 1 或 0 的整数常量或整数变量，并将其赋给位字段，C++ 会处理转换。同样，比较运算符（如 `==`、`<` 和 `>`）处理位的方式与处理整数相同。

当你想要存储 0 或 1 时，可以使用单个位。如果要存储较大的值，则需要更多位。表 14-2 显示，表示值 2 或 3 至少需要两位存储空间。同样，表示 4、5、6 或 7 需要三位。当你想要存储一个小值，其所需存储空间多于一位，但少于一个字节或整数时，只需增加位字段声明中冒号后的数字即可。例如，`int ifield:2;` 声明一个大小为两位的字段。在两位字段中，可以存储四个值——00、01、10 和 11。如果你查看表 14-2，可以看到这四个值分别相当于十进制值 0、1、2 和 3。

如果你将 0 或 1 以外的值赋给只能存储一位的位字段，则除了最右边的位外的所有位，或者最右边的位为 1。

不能将地址运算符（&）与位字段一起使用。只能存储整个字节或更大对象的地址。

## 两真一假：使用单个位存储数据

- 1. 在大多数计算机系统中，存储在 `int` 中的 0 或 1 所需的存储空间少于在 `double` 中存储相同值所需的空间。
- 2. 在所有计算机系统中，存储在位中的 0 或 1 所占空间远小于在整数或 `double` 中存储相同值所占的空间。
- 3. 你通过在标识符前使用数据类型 `bit` 将字段声明为单个位。

## 将一组位字段转换为整数值

为方便起见，你可以将一组位字段视为一个字节或整数。例如，考虑图 14-6 中显示的 Employee 类的部分定义。除了 ID 号之外，每个 `Employee` 包含八个是或否字段，用于指示 Employee 属性，例如 `Employee` 是否全职，以及 `Employee` 是否需要医疗保险扣除。

```cpp
class Employee
{
  private:
    int idNum;
    unsigned isFullTime:1;
    unsigned deductMedicalInsurance:1;
    unsigned deductDentalInsurance:1;
    unsigned deductLifeInsurance:1;
    unsigned deductUnionDues:1;
    unsigned deductSavingsBonds:1;
    unsigned deductRetirementPlan:1;
    unsigned deductCharitableContribution:1;
};
```

图 14-6 Employee 类的部分定义

当你在对象的位字段中存储 0 和 1 时，可以将它们视为单独的字段或一个整体。例如，图 14-7 显示了一个不是全职且选择了牙科保险、人寿保险和储蓄债券选项，但未选择其他选项的 Employee 在计算机内存中的显示方式。用 1 表示是，0 表示否，Employee 的八个独立标志形成二进制数 00101100。（标志 0 表示类中列出的第一个字段——isFullTime。）如果你将这组标志视为二进制数，并为每一列分配二进制计数系统的列值，那么 Employee 的扣除组值为 32 + 8 + 4，即十进制系统中的 44。

![](img/931ae0131a3043a96531f0f62c6ccd8c_708_0.png)

图 14-7 带有三个选定属性的 Employee 表示

假设你需要出于某种目的选择选择了三个选项（人寿保险、牙科保险和储蓄债券）的 Employee；也许你将为选择这三个特定选项且未选择其他选项的 Employee 提供折扣扣除。你可以使用如下的 if 语句来选择适当的 Employee 并显示消息：

```cpp
if(deductMedicalInsurance == 0 && deductDentalInsurance == 1 && deductLifeInsurance == 1 && deductUnionDues == 0 && deductSavingsBonds == 1 && deductRetirementPlan == 0 && deductCharitableContribution == 0)
    cout << " Special combination!" << endl;
```

或者，你可以利用选择这三个选项的 Employee 在位字段中持有组合值 44 的知识，并使用类似下面的语句：

```cpp
if(codes == 44)
    cout << " Special combination!" << endl;
```

当然，第二个选项更容易编写，尽管它更晦涩。如果你使用这种技术，则应该在程序注释中说明 44 的含义，或创建一个保存所需值的命名常量。图 14-8 显示了一个完整的 Employee 类，包括一个 convertBitsToInt() 函数，用于计算类中位字段的组合十进制值。

Employee 类的 setFields() 函数提示用户输入 Employee 的 ID 号，以及关于类中每个位字段值的是或否问题的答案。因为 cin 运算符使用正在读取值的变量的地址，而且你不能使用位的地址，所以 setFields() 函数需要一个临时整数对象用于数据输入。临时对象接受输入值，然后将其分配给相应的位字段。

```cpp
class Employee
{
    private:
        int idNum;
        unsigned isFullTime:1;
        unsigned deductMedicalInsurance:1;
        unsigned deductDentalInsurance:1;
        unsigned deductLifeInsurance:1;
        unsigned deductUnionDues:1;
        unsigned deductSavingsBonds:1;
        unsigned deductRetirementPlan:1;
        unsigned deductCharitableContribution:1;
    public:
        void setFields();
        void showEmployee();
        unsigned convertBitsToInt();
};
```

图 14-8 Employee 类（续）

```cpp
void Employee::setFields()
{
    int temp;
    cout << endl << "Enter ID number ";
    cin >> idNum;
    cout << "Enter 1 or 0 for yes or no ";
    cout << "To each of the following questions." << endl;
    cout << "Is Employee full time? ";
    cin >> temp;
    isFullTime = temp;
    cout << "Medical insurance? ";
    cin >> temp;
    deductMedicalInsurance = temp;
    cout << "Dental insurance? ";
    cin >> temp;
    deductDentalInsurance = temp;
    cout << "Life insurance? ";
    cin >> temp;
    deductLifeInsurance = temp;
    cout << "Union? ";
    cin >> temp;
    deductUnionDues = temp;
    cout << "Savings bonds? ";
    cin >> temp;
    deductSavingsBonds = temp;
    cout << "Retirement plan? ";
    cin >> temp;
    deductRetirementPlan = temp;
    cout << "Charitable contribution? ";
    cin >> temp;
    deductCharitableContribution = temp;
}
void Employee::showEmployee()
{
    cout << "ID #" << idNum << " ";
    cout << "deductCharitableContribution" << deductCharitableContribution <<
           deductRetirementPlan << deductSavingsBonds <<
           deductUnionDues << deductLifeInsurance <<
           deductDentalInsurance << deductMedicalInsurance <<
           isFullTime;
}
```

图 14-8（续）

```cpp
unsigned Employee::convertBitsToInt()
{
   unsigned temp;

   temp = deductCharitableContribution * 128
      + deductRetirementPlan * 64
      + deductSavingsBonds * 32
      + deductUnionDues * 16
      + deductLifeInsurance * 8
      + deductDentalInsurance * 4
      + deductMedicalInsurance * 2
      + isFullTime * 1;

   return temp;
}
```

图 14-8（续）

> 30 在图 14-8 的 `convertBitsToInt()` 函数中，将 `isFullTime` 乘以 1（在 `return` 语句之前）不会更改 `isFullTime` 的值。乘法被明确说明以保持一致性，因为所有其他位字段都乘以它们的位值。

> 33 在图 14-8 的 `convertBitsToInt()` 函数中，你可能更愿意为每个 2 的幂值（128、64 等等）使用命名常量。此示例不使用命名常量，以便示例保持简短且更易于你跟随。

为了避免 `convertBitsToInt()` 函数中冗长的乘法操作字符串，你可以创建以下版本的函数：

```cpp
unsigned Employee::getCodes()
{
   int *p = &idNum;
   *p++;
   return *p;
}
```

在此版本中，指针被设置为 idNum 的地址，然后指针递增，以便它持有包含 Employee 代码的位的整数的第一个位的地址。返回的是该地址处的整数值，而不仅仅是一个位的值。

`showEmployee()` 函数出于演示目的显示字段位值。一个完整开发的 `Employee` 类可能会包含一个更具描述性的 `showEmployee()` 函数，以阐明 Employee 关于每个扣除选项的状态。
