

考虑一个如图 12-30 所示的简单 Dog 类。它保存 Dog 的名称和年龄，并支持重载的插入和提取运算符。在此示例中，用于数据输入的重载提取运算符使用带阴影的 if 语句，如果 Dog 的年龄高于指定限制，则实例化并抛出一个 RangeException 对象（如图 12-23 所定义）。

```
class Dog
{
   friend ostream& operator<<(ostream&, Dog&);
   friend istream& operator>>(istream&, Dog&) throw(RangeException);
   private:
      string name;
      int age;
};
ostream& operator<<(ostream& out, Dog& dog)
{
   out << dog.name << " Age: " << dog.age << " years old";
   return out;
}
istream& operator>>(istream& in, Dog& dog)
{
   const int HIGH_AGE = 20;
   cout << "Enter dog's name ";
   in >> dog.name;
   cout << "Enter age ";
   in >> dog.age;
   if(dog.age > HIGH_AGE)
   {
      RangeException re(dog.age);
      throw(re);
   }
   return in;
}
```

图 12-30 Dog 类

```
class KennelReservation
{
   friend ostream& operator<<(ostream&, KennelReservation);
   friend istream& operator>>(istream&, KennelReservation&)
      throw (RangeException);
   private:
      int kennelNumber;
      Dog dog;
      int month;
      int day;
};
ostream& operator<<(ostream& out, KennelReservation res)
{
   out << "Reservation for " << res.dog << " for " <<
      res.month << "/" << res.day << " for kennel #" <<
      res.kennelNumber;
   return out;
}
istream& operator>>(istream& in, KennelReservation& res)
   throw (RangeException)
{
   cout << "Enter kennel # ";
   in >> res.kennelNumber;
   cout << "Enter month: ";
   in >> res.month;
   cout << "Enter day: ";
   in >> res.day;
   in >> res.dog; // call to Dog operator>>()
   return in;
}
```

图 12-31 KennelReservation 类

在图 12-31 的 KennelReservation 类中，如果程序使用 Visual C++ 编译，则两个带阴影的异常规范都可以删除，该类仍能正常工作。但是，它们提供了有用的文档。如果没有异常规范，使用 KennelReservation 类的客户端可能不知道或忘记 Dog 类会抛出异常。在 KennelReservation 输入函数的原型和头部中使用异常规范子句，可以提醒用户可能希望将 KennelReservation operator>>() 调用放在 try 块中，并且可能希望捕获任何可能抛出的 RangeException 对象。

图 12-32 显示了一个实例化 KennelReservation 对象的 main() 函数，图 12-33 显示了一个典型函数。当用户输入 KennelReservation 数据时，Dog 数据也会被输入。当用户的数据导致异常时，istream 输入函数将异常抛给 KennelReservation 输入函数，后者再将异常抛给 main()，main() 随后捕获它并显示一条消息。在此 main() 函数中，允许 Dog 具有较高的年龄，但会发出一条警告消息。其他使用 KennelReservation 类的客户端程序可能会使用默认年龄或要求用户重新输入年龄。

```
int main()
{
   KennelReservation aRes;
   try
   {
      cin >> aRes;
   }
   catch (RangeException re)
   {
      cout << "Age was entered as " << re.getUser() <<
         "." << endl;
      cout << "That is a very high age, " <<
         "but technically possible." << endl;
      cout << "Please call the owner and verify the age." <<
         endl;
   }
   cout << aRes << endl;
   return 0;
}
```

图 12-32 实例化 KennelReservation 的 main() 函数

![](img/931ae0131a3043a96531f0f62c6ccd8c_611_0.png)

图 12-33 图 12-32 中程序的典型执行

### 两个真相和一个谎言：展开堆栈

- 1. 如果函数不捕获抛出的异常，那么它调用的另一个函数可以捕获它。
- 2. 每次程序调用函数时，函数结束时逻辑应返回的位置的地址都存储在称为堆栈的内存位置中。
- 3. 函数可能包含异常规范，但不包含任何 throw 语句。

## 重新抛出异常

在上一节的 KennelReservation 示例中，Dog 类函数将异常抛给了 KennelReservation 类函数。KennelReservation 函数没有捕获该异常，因此异常自动沿堆栈向上抛给了 main() 函数。如果 main() 没有捕获该异常，程序将终止。

KennelReservation 函数被编写为不处理异常，但也可以编写为处理它，然后异常就会在那里停止，而不会沿堆栈向上传递到 main()。作为另一种替代方案，KennelReservation 函数可以编写为部分处理异常，但仍将其发送到 main()。当 catch 块接收到异常时，它可以完全处理它，部分处理并传递它，或者只是传递它。重新抛出异常是将捕获的异常显式传递给更高级别 catch 块的行为。你可以使用以下语句重新抛出异常：

```
throw;
```

图 12-34 显示了 KennelReservation 类的重写 operator>>() 函数。与图 12-31 相比，唯一的更改是带阴影的部分：

- 接受 Dog 信息的语句已放置在 try 块中。
- 而不是允许任何抛出的异常只是沿链传递，插入了一个 catch 块以显示关于犬舍实施的购买保险单新规则的消息。
- throw 语句将捕获的 RangeException 对象沿堆栈向上抛给任何调用此函数的函数。

```
istream& operator>>(istream& in, KennelReservation& res)
{
    cout << "Enter kennel # ";
    in >> res.kennelNumber;
    cout << "Enter month: ";
    in >> res.month;
    cout << "Enter day: ";
    in >> res.day;

    try
    {
        in >> res.dog; // call to Dog operator>>()
    }
    catch (RangeException re)
    {
        cout << endl << "Note - as of January first" << endl <<
            "owners of dogs that are " << re.getUser() <<
            " years old " << endl <<
            "are required to purchase " <<
            "a $20 insurance policy" << endl << endl;
        throw;
    }
    return in;
}
```

图 12-34 先处理后重新抛出异常的函数

图 12-35 显示了将修订后的 KennelReservation 类 operator>>() 函数插入到图 12-31 程序中的执行情况。从输出可以看出，当 Dog 类抛出异常时，KennelReservation 类通过显示保险消息来处理它，然后 main() 通过显示提醒与所有者核对年龄准确性的消息来进一步处理它。

![](img/931ae0131a3043a96531f0f62c6ccd8c_613_0.png)

图 12-35 图 12-34 中程序的典型执行

