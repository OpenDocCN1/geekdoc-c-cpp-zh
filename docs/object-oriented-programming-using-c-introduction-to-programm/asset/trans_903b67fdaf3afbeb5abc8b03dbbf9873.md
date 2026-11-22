

int main()
{
   InsurancePolicy aPolicy;
   aPolicy.setPolicy(1771, "Johnson", 299.95);
   cout << "Directly from main(), annual rate is "
      << aPolicy.annualRate << endl;
   /* cout << "Directly from main(), policy holder is "
      << aPolicy.policyHolder << endl; */
   /* cout << "Directly from main(), policy number is "
      << aPolicy.policyNumber << endl; */
   return 0;
}

图 10-10 使用 InsurancePolicy 类的程序

然而，图 10-10 中两个带阴影且被注释的 cout 语句是不正确的。如果从其中任何一条语句中移除注释标记，程序将无法编译，并且会收到一条错误消息，指出你无法访问类的 protected 或 private 成员。InsurancePolicy 类的字段 policyNumber 和 policyHolder 无法从 main() 函数内部访问，因为它们不是 public 的。

如果派生类 AutomobileInsurancePolicy 在从 InsurancePolicy 继承时使用 protected 访问说明符，则以下语句成立：

- 字段 policyNumber（在 InsurancePolicy 中为 private）在派生类中不可访问。
- 字段 policyHolder（在基类中为 protected）在派生类中保持 protected。
- 字段 annualRate（在基类中为 public）在派生类中变为 protected。
- 函数 setPolicy() 和 showPolicy()（在 InsurancePolicy 中为 public）在派生类中变为 protected。

换句话说，使用 protected 继承说明符时，基类的所有 public 和 protected 成员在子类中都变为 protected，而基类的所有 private 成员对子类而言仍然不可访问。

假设你希望基类的三个 protected 和 public 成员（policyHolder、annualRate 和 setPolicy()）在 AutomobileInsurancePolicy 类中保持 protected，但你只希望 showPolicy() 函数变为 public。你仍然可以使用 protected 访问派生 AutomobileInsurancePolicy，但也可以仅为 showPolicy() 函数覆盖 protected 继承访问说明符。在 AutomobileInsurancePolicy 类定义中，你可以添加图 10-11 所示的代码。

带阴影的语句表明，showPolicy() 函数在 AutomobileInsurancePolicy 内部的访问权限为 public，尽管 InsurancePolicy 的所有其他 public 成员在子类 AutomobileInsurancePolicy 中都是 protected。请注意，在更改其访问权限的语句中，showPolicy() 函数名后不使用括号。如果使用了，C++ 编译器将尝试多次声明同一函数。

```
class AutomobileInsurancePolicy : protected InsurancePolicy
// inheritance is still protected
{
public:
    InsurancePolicy::showPolicy;
    // showPolicy() is public in the
    // AutomobileInsurancePolicy class
}
```

图 10-11 具有一个函数访问权限覆盖类访问说明符的 AutomobileInsurancePolicy 类

要使 showPolicy() 函数在 AutomobileInsurancePolicy 子类中变为 public，图 10-11 中带阴影的语句必须出现在 AutomobileInsurancePolicy 类的 public 部分中。该语句包括 public 类名以及其访问权限将不同于继承访问说明符所指示内容的方法名。InsurancePolicy 类名和作用域解析运算符必须出现在 showPolicy() 函数名之前。此外，最奇怪的是，子类中 showPolicy() 函数名后没有括号。showPolicy 的使用既不是函数定义也不是函数调用，你必须省略括号才能使程序无错误地编译。

InsurancePolicy 类中 public 的 showPolicy() 函数在 AutomobileInsurancePolicy 类中也是 public 的，尽管使用了 protected 继承。showPolicy() 函数可以与任何 InsurancePolicy 或 AutomobileInsurancePolicy 对象一起在 main() 函数（或其他函数）中使用。如果 showPolicy() 在子类中保持 protected，那么只有 InsurancePolicy 或 AutomobileInsurancePolicy（或其未来后代）的成员函数才能使用它。

在 AutomobileInsurancePolicy 类中，showPolicy() 函数的 protected 访问说明符被覆盖。在此示例中，showPolicy() 获得的访问权限比其他类成员更宽松，但该函数的访问权限并不比其在 InsurancePolicy 中原本拥有的更宽松。你可以覆盖父类中函数的原始访问说明符，以使其在子类中更宽松。但是，你可以覆盖继承的访问权限，以使单个成员的访问权限更保守。

记住：对于大多数 C++ 类，数据是 `private` 或 `protected`，而大多数函数是 `public`。大多数继承使用 `public` 访问权限激活，以便子类成员保留与父类中相同的访问权限。但是，你可以通过使用任意三种访问说明符进行继承，并覆盖特定子类成员的访问说明符，来实现各种效果。

> 作为子类成员应具有不同权限的现实生活类比，请考虑一位拥有资金的家长，该资金可用于某些函数（例如 `payCollegeTuition()`），但不可用于其他函数（例如 `throwWildParty()`）。

## 关于覆盖继承访问权限的两个真相和一个谎言

- 基类中为 `private`、`protected` 或 `public` 的成员可以使用 `private`、`protected` 或 `public` 访问权限进行继承；因此存在九种可能的组合。
- 你可以覆盖任何特定类成员的类访问说明符；在对函数执行此操作时，函数名后不使用括号。
- 使用 `protected` 继承说明符时，基类的所有成员在子类中都变为 protected。

## 覆盖和重载父类函数

当从现有类派生新类时，派生类可以访问基类中的非 private 成员函数。新类也可以拥有自己的成员函数。这些函数的名称可以与基类中的函数名称相同。任何与父类具有相同名称和参数列表的子类函数都会覆盖父类函数；任何与父类名称相同但参数列表与父类不同的子类函数都会重载父类函数。

> 当子类函数覆盖父类函数时，如果你重新定义了该函数，仍然可以调用父类函数。

回顾图 10-8 中的 `Person` 类，并在图 10-42 中为方便起见重复显示。（在此示例中，数据字段已声明为 `protected`，以便子类可以直接访问它们。）它包含三个字段（`idNum`、`lastName` 和 `firstName`）以及三个函数（`setFields()`、`outputData()` 和 `getId()`）。

```
class Person
{
    protected:
        int idNum;
        string lastName;
        string firstName;
    public:
        void setFields(int, string, string);
        void outputData();
        int getId();
};
void Person::setFields(int num, string last, string first)
{
    idNum = num;
    lastName = last;
    firstName = first;
}
void Person::outputData()
{
    cout << "ID #" << idNum << " Name: " <<
        firstName << " " << lastName << endl;
}
int Person::getId()
{
    return idNum;
}
```

图 10-12 Person 类

假设你创建一个名为 Employee 的类，它从 Person 派生。Employee 类继承了 Person 的成员，因此每个 Employee 都有 idNum、lastName 和 firstName；此外，Employee 还包括一个部门编号和一个每小时工资率。Employee 类还包含一个新的 setFields() 函数，因为它有额外的数据成员——部门编号和工资率——必须予以容纳。图 10-13 显示了 Employee 类的定义。带阴影的 setFields() 函数与父类中的 setFields() 函数同名，但具有扩展的参数列表，以便可以为部门编号和工资分配值。

```
class Employee : public Person
{
    private:
        int dept;
        double hourlyRate;
    public:
        void setFields(int, string, string, int, double);
    :
```

图 10-13 Employee 类定义

