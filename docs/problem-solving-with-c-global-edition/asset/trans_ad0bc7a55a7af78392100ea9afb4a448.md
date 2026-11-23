

我们将在本章稍后的小节“protected 限定符”中讨论绕过基类私有成员变量这一限制的一种可能方法。

## 陷阱 私有成员函数实际上不被继承

如前一节“陷阱”部分所述，基类中私有的成员变量（或成员函数）在基类的接口和实现之外均不可直接访问，即使在派生类的成员函数定义中也是如此。请注意，私有成员函数与私有变量一样，都不可直接使用。但在成员函数的情况下，这一限制更为严重。私有变量可以通过访问器或修改器成员函数间接访问。私有成员函数则根本不可用。就好像该私有成员函数根本没有被继承一样。

这不应该成为问题。私有成员函数应仅用作辅助函数，因此其使用应限于定义它们的类。如果你希望某个成员函数在多个继承类中用作辅助成员函数，那么它就不仅仅是一个辅助函数，你应该将该成员函数设为公有。

## protected 限定符

如你所见，在派生类的定义或实现中，你无法访问私有成员变量或私有成员函数。有一类成员变量和函数，允许它们在派生类中按名称访问，但在其他任何地方（例如在非派生类中）均不可访问。如果在类的成员变量或成员函数前使用限定符 protected，而非 private 或 public，那么对于除派生类以外的任何类或函数，其效果与将该成员变量标记为 private 相同；然而，在派生类中，该变量可以按名称访问。

例如，考虑从基类 Employee 派生的类 HourlyEmployee。在 HourlyEmployee::print_check 的定义中，我们被要求使用访问器和修改器成员函数来操作继承的成员变量。如果类 Employee 中的所有私有成员变量都使用关键字 protected 而非 private 进行标记，那么派生类 Employee 中 HourlyEmployee::print_check 的定义可以简化为以下内容：

```
void HourlyEmployee::print_check( )
//Only works if the member variables of Employee are marked
//protected instead of private.
{
 net_pay = hours * wage_rate;
 cout << "\n\n_______________________\n";
 cout << "Pay to the order of " << name << endl;
 cout << "The sum of " << net_pay << " Dollars\n";
 cout << "____________________________\n";
 cout << "Check Stub: NOT NEGOTIABLE\n";
 cout << "Employee Number: " << ssn << endl;
 cout << "Hourly Employee: \n hours worked: " << hours
 << " Rate: " << wage_rate << " Pay: " << net_pay
 << endl;
 cout << "____________________________\n";
}
```

在派生类 HourlyEmployee 中，继承的成员变量 name、net_pay 和 ssn 可以按名称访问，前提是它们在基类 Employee 中被标记为 protected（而非 private）。然而，在任何非从类 Employee 派生的类中，这些成员变量都被视为标记为 private。

基类中受保护的成员变量在任何派生类中表现得好像也被标记为 protected。例如，假设你定义了类 HourlyEmployee 的派生类 PartTimeHourlyEmployee。类 PartTimeHourlyEmployee 继承了类 HourlyEmployee 的所有成员变量，包括 HourlyEmployee 从类 Employee 继承的成员变量。因此，类 PartTimeHourlyEmployee 将拥有成员变量 net_pay、name 和 ssn。如果这些成员变量在类 Employee 中被标记为 protected，那么它们可以在类 PartTimeHourlyEmployee 的函数定义中按名称使用。除了派生类（以及派生类的派生类等）之外，标记为 protected 的成员变量与标记为 private 的处理方式相同。

我们主要介绍受保护成员变量的讨论，是因为你会看到它们被使用，并且应该对它们熟悉。许多，但并非所有编程权威都认为使用受保护成员变量是不良风格。他们说这违背了隐藏类实现的原则，所有成员变量都应标记为 private。如果所有成员变量都标记为 private，则继承的成员变量无法在派生类函数定义中按名称访问。然而，这并不像听起来那么糟糕。继承的私有成员变量可以通过调用读取或修改私有继承变量的继承函数来间接访问。由于各方观点不一，你需要自行决定是否使用受保护成员。

> **受保护成员**
> 
> 如果在类的成员变量前使用限定符 protected，而非 private 或 public，那么对于除派生类（或派生类的派生类等）以外的任何类或函数，情况与将该成员变量标记为 private 相同。然而，在派生类成员函数的定义中，该变量可以按名称访问。同样，如果在类的成员函数前使用限定符 protected，那么对于除派生类（或派生类的派生类等）以外的任何类或函数，这与将该成员函数标记为 private 相同。然而，在派生类成员函数的定义中，受保护函数可以被使用。继承的受保护成员在派生类中被继承，就好像它们在派生类中被标记为 protected。换句话说，如果某个成员在基类中被标记为 protected，那么它可以在所有子孙类的定义中按名称访问，而不仅仅是直接从基类派生的那些类。

## 自我测试练习

- 1. 以下程序是否合法（假设已添加适当的 #include 和 using 指令）？
  ```
  void show_employee_data(const Employee object);
  int main()
  {
      HourlyEmployee joe("Mighty Joe",
      "123-45-6789", 20.50, 40);
      SalariedEmployee boss("Mr. Big Shot",
      "987-65-4321", 10050.50);
      show_employee_data(joe);
      show_employee_data(boss);
      return 0;
  }
  void show_employee_data(const Employee object)
  {
      cout << "Name: " << object.get_name() << endl;
      cout << "Social Security Number: "
      << object.get_ssn() << endl;
  }
  ```

- 2. 为类 SmartBut 提供一个定义，它是我们在此提供的基类 Smart 的派生类。无需考虑 #include 指令或命名空间细节。

```
class Smart
{
public:
    Smart( );
    void print_answer( ) const;
protected:
    int a;
    int b;
};
```

该类应包含一个名为 crazy 的 bool 类型附加数据字段、一个不带参数并返回 bool 类型值的附加成员函数，以及合适的构造函数。新函数名为 is_crazy。你无需提供任何实现，只需给出类定义。

- 3. 以下是否为在自我测试练习 2 中讨论的派生类 SmartBut 中成员函数 is_crazy 的合法定义？请解释你的答案。（请记住，问题询问的是是否合法，而非是否是一个合理的定义。）

```
bool SmartBut::is_crazy( ) const
{
    if (a > b)
        return false;
    else
        return true;
}
```

## 成员函数的重定义

在派生类 HourlyEmployee（显示 15.4）的定义中，我们给出了新成员函数 set_rate、get_rate、set_hours 和 get_hours 的声明。我们还只给出了从类 Employee 继承的成员函数中仅一个函数的声明。未给出函数声明的继承成员函数（例如 set_name 和 set_ssn）将不变地继承。它们在类 HourlyEmployee 中的定义与在基类 Employee 中的定义相同。当你定义像 HourlyEmployee 这样的派生类时，你只列出那些你希望更改定义并在派生类中具有不同定义的继承成员函数的函数声明。如果你查看显示 15.6 中给出的类 HourlyEmployee 的实现，你会发现我们已重新定义了继承的成员函数 print_check。类 SalariedEmployee 也为成员函数 print_check 给出了新定义，如显示 15.7 所示。此外，这两个类给出的定义彼此不同。函数 print_check 在派生类中被重新定义。

