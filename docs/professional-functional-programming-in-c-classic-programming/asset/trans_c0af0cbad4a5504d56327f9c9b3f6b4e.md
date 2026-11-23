

| 可枚举函数 | 语言集成 |
| :--- | :--- |
| Aggregate | |
| All | |
| Any | |
| Average | |
| Contains | |
| Count | |
| Distinct | |
| GroupBy | group... by |
| GroupJoin | |
| Intersect | |
| Join | join... on |
| Max | |
| Min | |
| OrderBy | orderby |
| OrderByDescending | orderby... descending |
| Reverse | |
| Select | select |
| SelectMany | select |
| Skip | |
| Sum | |
| Take | |
| ThenBy | |
| Union | |
| Where | where |

在稍微复杂一点的数据类基础上，这里有一个使用排序、分组和选择组合的示例：

```
public class CountryInfo {
    public CountryInfo(string name, int areaKM2, int population) {
        this.Name = name;
        this.AreaKM2 = areaKM2;
        this.Population = population;
    }
    public string Name { get; set; }
    public int AreaKM2 { get; set; }
    public int Population { get; set; }

    public override string ToString() {
        return String.Format("{0}, Area km^2: {1}, Population: {2}", Name, AreaKM2, Population);
    }
}
```

...

```
var list = new CountryInfoList();

var grouplist =
from info in list
orderby info.Population
group info by info.Population / 1000000
into g
select new {
Group = g,
PopulationGroup = g.Key,
MaxPopulation = g.Max(info => info.Population)
};
```

```
var grouplist_2 = list.
OrderBy(i => i.Population).
GroupBy(i => i.Population / 1000000).
Select(g => new {
Group = g.Key,
PopulationGroup = g.Key,
MaxPopulation = g.Max(info => info.Population)
});
```

该示例使用了另一个C# 3.0语言特性：匿名类型。这些特性是为满足需要投影的查询场景而引入的。投影用于从一个或多个源创建结果集，其中结果集组合了来自源的不同形状的信息片段。分组就是其中一个示例，连接是另一个示例：

```
var countries = new CountryInfoList();
var people = new CountryPerson[] {
new CountryPerson(Name = "Bert Bott", Country="Brazil"),
new CountryPerson(Name = "Jill Jones", Country = "Cameroon")
};
```

```
var joinedList =
from person in people
join country in countries
on person.Country equals country.Name
select new {
Name = person.Name,
Country = person.Country,
Population = country.Population
});
```

```
var joinedList2 =
people.Join(countries, p => p.Country, c => c.Name,
(p, c) => new {
Name = p.Name,
Country = c.Country,
Population = c.Population
}));
```

匿名类型也是持久数据类型，其含义与第16章中关于不可变数据的讨论一致。不幸的是，由于它们没有名称，因此仅限于相当特定的用例，但它们是LINQ拼图中的又一部分。

LINQ to Objects是一个构建非常良好的系统。实现查询功能的函数全部在函数意义上是纯函数，并且模仿了许多函数式环境长期提供的高阶函数。它们使用lambda表达式作为抽象手段，这有助于使它们完全与类型无关。这些函数大量依赖于.NET接口IEnumerable<T>和IEnumerator<T>对迭代器的支持，以及C# 2.0的迭代器特性。

借助扩展方法特性，可以构建链式调用——函数式语言通常提供特殊的链式语法支持，而单子也朝着同一方向发展。最后，匿名类型和var关键字等特性协同工作，添加了程序员在编写查询时所熟悉的投影功能。

## LINQ到查询后端

表达式树（其基础在第7章中已讨论）提供了对“代码即数据”的理解。它们在C#中实现的一个有趣方面是，调用者不知道也不关心传递给另一个函数的表达式是作为可执行表达式存储，还是作为表达式树存储。请看这段代码：

```
namespace Compiled {
public static class IntExtensionsCompiled {
public static int Mangle(this int value, Func<int, int> mangler) {
return mangler(value);
}
}
}
```

这是一个扩展方法，它接受一个lambda表达式并在值上调用它。你可以这样使用它：

```
namespace ManglerDemo {
using Compiled;
public class ManglerTesterCompiled {
public static void ShowIt() {
    int val = 42;

    // result will be 42*42 here
    int result = val.Mangle(x => x * x);
    Console.WriteLine(result);
}
}
```

扩展方法Mangle也可以这样实现：

```
namespace Expressions {
    public static class IntExtensionsExpressions {
        public static int Mangle(this int value, Expression<Func<int, int>> mangler) {
            // let's just leave the mangler before we do anything with it
            Func<int, int> mangledMangler =
                Expression.Lambda<Func<int, int>>(
                    Expression.Add(mangler.Body, Expression.Constant(23)),
                    mangler.Parameters).Compile();

            return mangledMangler(value);
        }
    }
}
```

在这种情况下，接受委托的变量类型是Expression<Func<int, int>>，而不仅仅是Func<int, int>。这指示C#编译器将参数作为表达式树接收和存储，而不是编译后的委托。结果，表达式在最终执行之前可以被分析甚至修改。

在这种情况下，调用者会是什么样子？如下所示：

```
namespace ManglerDemo {
    using Expressions;

    public class ManglerTesterExpressions {
        public static void ShowIt() {
            int val = 42;

            // result will be 42*42 + 23 - but
            // my own code is exactly the same as before!
            int result = val.Mangle(x => x * x);
            Console.WriteLine(result);
        }
    }
}
```

这几乎与之前完全相同。唯一的区别是using行引入了Expressions命名空间而不是Compiled。这足以让解析机制找到一个名为Mangle的不同扩展方法，其参数类型也略有不同。从调用者角度来看，这是不可见的，传入的委托在执行前被更改这一事实也是不可见的。

在LINQ的情况下，这一事实被用于一个有趣的目的。它允许LINQ基础架构获取传递给本章前面你所见过的那些LINQ方法（如Where()、Select()、GroupBy()等）的委托，并将其传递给一个解析和翻译表达式的过程。表达式完全可能不会以其字面形式执行，而是被翻译成另一种语言，以使其执行更高效。

简而言之，这就是LINQ执行你在C#代码中编写的查询并将其作为SQL查询在数据库服务器上运行的方式。由于该系统基于你可以在自己的类型中实现的接口，因此它是可扩展的，并且现在有许多独立的LINQ提供程序，允许你通过LINQ查询各种数据存储——例如第三方ORM工具，也包括Amazon或Twitter等数据源。

## 并行化

随着.NET 4.0中并行扩展（PFX）的加入，LINQ已成为使用纯函数式API实现轻松并行化的绝佳示例。有一个辅助函数AsParallel()，它将IEnumerable<T>转换为名为ParallelQuery<T>的对象。其效果是，转换后对象上适用一组不同的扩展方法，在这里是ParallelEnumerable类中的方法。这些扩展方法与之前Enumerable类中所示的方法具有相同的名称，因此调用代码再次看起来与之前相同。但这些方法的工作方式不同，它们会自动分区源序列并运行多个并行任务，而不是仅运行一个顺序任务。此功能称为PLINQ，即并行LINQ。

> PFX使用巧妙的算法来确定Task实例最终如何并行化——实际上，是否并行化——在任何给定的硬件上。PLINQ不会直接影响这一点；它只是通过运行Tasks与PFX基础架构进行交互。

例如，这是一个迭代器的代码：

```
static IEnumerable<int> GetValues() {
    int i = 0;
    while (i < 20) {
        Console.WriteLine("{0} Returning {1}", Task.CurrentId, i);
        yield return i++;
    }
}
```

输出行包括从PFX基础架构检索到的值，即当前正在执行的任务的ID。（这是int?类型的值；当代码不在Task实例中运行时，它为null。）下面是一个计算迭代器中值之和的普通LINQ调用及其输出：

```
Console.WriteLine(GetValues().Sum());
```

0 Returning 0

