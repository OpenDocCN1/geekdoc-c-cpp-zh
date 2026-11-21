

## 如何实现 IEnumerable<> 接口

foreach 循环仅适用于实现 IEnumerable<> 接口的泛型集合。因此，如果要在自定义的泛型集合上使用 foreach 循环，必须实现 IEnumerable<> 接口。例如，要在本章介绍的 CustomList<> 类定义的泛型集合上使用 foreach 循环，必须为该类实现 IEnumerable<> 接口，如图 15-11 所示。

首先，可以为 IEnumerable<> 接口生成方法存根。这会为常规 IEnumerable 接口和泛型 IEnumerable<> 接口生成 GetEnumerator 方法的存根。但是，只需为泛型 IEnumerable<> 接口实现 GetEnumerator 方法。

实现此功能的最简单方法是编写一个遍历列表中每个项的 foreach 循环。然后，可以将 yield 关键字与 return 关键字一起使用，将当前项返回给枚举器对象并让出控制权。在此图中，枚举器对象是名为 list 的 CustomList<Product> 对象。每次执行图末尾所示的 foreach 循环时，枚举器对象（即列表）都会返回一个 Product 对象并将控制权让给 foreach 循环。这样，foreach 循环就可以在将控制权交还给枚举器对象之前调用 Product 对象的 ToString 方法。简而言之，这使得图中所示的两个循环能够同步。

## 实现 IEnumerable<> 接口的类

```
public class CustomList<T> : IEnumerable<T>
{
    private List<T> list = new List<T>();

    // other members

    public IEnumerator<T> GetEnumerator()
    {
        foreach (T item in list)
        {
            yield return item;
        }
    }

    System.Collections.IEnumerator System.Collections.IEnumerable.GetEnumerator()
    {
        throw new NotImplementedException();
    }
}
```

## 使用该类的代码

```
Product p1 = new Product("VB12", "Murach's Visual Basic 2012", 54.50m);
Product p2 = new Product("C#12", "Murach's C# 2012", 54.50m);
CustomList<Product> list = new CustomList<Product>();
list.Add(p1);
list.Add(p2);

foreach (Product p in list)
{
    Console.WriteLine(p.ToString());
}
```

## 说明

- foreach 循环仅适用于实现 IEnumerable<> 接口的泛型集合。因此，如果要在自定义的泛型集合上使用 foreach 循环，必须实现 IEnumerable<> 接口。
- 实现 GetEnumerator 方法时，可以将 yield 关键字与 return 关键字一起使用，将当前元素返回给实现 IEnumerable<> 接口的对象并让出控制权。

## 如何编写使用泛型的接口

图 15-12 展示了如何定义泛型接口。特别是，它展示了如何定义名为 IGenericPersistable<> 的泛型接口。此接口的代码为业务对象提供了一种从数据库等数据源读取自身或将自身写入数据源的标准方式。

为了让您了解 IGenericPersistable<> 接口可能的用途，此图还展示了实现该接口的 Customer 类的一部分。在此，您可以看到为接口成员生成的存根。因此，Read 方法必须根据传入的 id 返回一个 Customer 对象。Save 方法必须接受一个 Customer 对象作为参数，并返回一个布尔值，指示保存是否成功。而 HasChanges 属性必须具有获取和设置属性的访问器，以指示 Customer 对象自上次保存以来是否已更改。

## 名为 IGenericPersistable<> 的使用泛型的接口

```
interface IGenericPersistable<T>
{
    T Read(string id);
    bool Save(T obj);
    bool HasChanges
    {
        get;
        set;
    }
}
```

## 实现 IGenericPersistable<> 接口的类

```
class Customer : IGenericPersistable<Customer>
{
    // other members

    public Customer Read(string id)
    {
        throw new NotImplementedException();
    }

    public bool Save(Customer obj)
    {
        throw new NotImplementedException();
    }

    public bool HasChanges
    {
        get
        {
            throw new NotImplementedException();
        }
        set
        {
            throw new NotImplementedException();
        }
    }
}
```

## 说明

- 定义接口时，可以使用泛型，就像定义使用泛型的类一样。
- 实现自定义的泛型接口时，可以指定类型参数，就像实现 .NET Framework 中的泛型接口一样。

## 展望

在本章中，您学习了如何使用接口。根据您进行的编程类型，您可能需要定义自己的接口，也可能不需要。但是，理解接口对于使用 .NET Framework 和使用 C# 等面向对象语言至关重要。

您还学习了如何定义使用泛型的类和接口。这样，您可以创建能够接受任何数据类型且仍然类型安全的集合类和接口。同样，根据您进行的编程类型，您可能永远不需要创建这类自定义集合类。但是，理解泛型有助于您了解 .NET Framework 中泛型集合类的内部工作原理。

完成本章后，您已具备开发面向对象程序所需的所有关键技能。不过，在下一章中，您将学习记录和组织这些类的一些新技能。这将使您更容易与其他程序员共享开发的类。

## 术语

- 接口
- 实现接口
- 多重继承
- 浅拷贝
- 深拷贝
- 泛型
- 约束

## 练习 15-1 实现 ICloneable 接口

在本练习中，您将创建一个包含实现 ICloneable 接口的 Customer 类的应用程序。该应用程序将创建一个包含预定义 Customer 对象克隆体的 List<>，并在列表框中显示克隆的客户，如下所示。为了简化此应用程序的开发，我们将为您提供起始窗体和类。

## Clone Customer 窗体的设计

![](img/02fb839fef7d0d6dbcc9389ed7c298da_508_0.png)

## 开发步骤

- 1. 打开 C:\C# 2012\Chapter 15\CloneCustomer 目录中的应用程序。
- 2. 显示窗体的代码，并注意 Load 事件处理程序会创建一个 Customer 对象，将其存储在名为 customer 的变量中，并在窗体顶部的标签中显示该客户。
- 3. 修改 Customer 类，使其实现 ICloneable 接口。
- 4. 为 Clone 按钮的 Click 事件添加事件处理程序。该事件处理程序应使用 Validator 类中的方法检查 Copies 文本框中的值，确保其存在且为整数。然后，它应创建一个包含所需数量的 Customer 对象克隆体的 List<> 对象。最后，它应在列表框中显示克隆的客户。
- 5. 运行应用程序并对其进行测试，以确保其正常工作。

## 练习 15-2 实现枚举器

在本练习中，您将修改练习 15-1 的解决方案，以便克隆体存储在实现枚举器的 CustomerList 对象中。

- 1. 如果尚未打开，请打开 C:\C# 2012\Chapter 15\CloneCustomer 目录中的应用程序。
- 2. 为 CustomerList 类实现 IEnumerable<Customer> 接口。（此类未在上一个练习中使用。）为此，请按图 15-11 中所述实现 GetEnumerator 方法。
- 3. 修改窗体类中的代码，使其将克隆的 Customer 对象存储在 CustomerList 对象中，而不是存储在 List<Customer> 对象中。
- 4. 运行应用程序并对其进行测试，以确保其正常工作。

