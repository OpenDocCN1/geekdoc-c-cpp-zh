

以多态方式处理对象时，我们通常不需要担心具体细节，但要调整基本工资，我们确实必须在执行时确定 Employee 对象的具体类型。第 46 行使用 instanceof 运算符来确定特定 Employee 对象的类型是否为 BasePlusCommissionEmployee。如果 currentEmployee 引用的对象是 BasePlusCommissionEmployee，则第 46 行的条件为 true。由于子类与其超类之间存在 is-a 关系，任何 BasePlusCommissionEmployee 子类的对象也会为 true。第 49–50 行将 currentEmployee 从 Employee 类型向下转型为 BasePlusCommissionEmployee 类型——只有当对象与 BasePlusCommissionEmployee 具有 is-a 关系时，这种转型才被允许。第 46 行的条件确保了这一点。如果我们要在当前 Employee 对象上调用子类方法 BasePlusCommissionEmployee 方法 getBaseSalary 和 setBaseSalary，则需要此转型——如你稍后将看到，直接在超类引用上尝试调用仅限子类的方法是一个编译错误。

**Common Programming Error 10.3**
将超类变量赋值给子类变量是一个编译错误。

**Common Programming Error 10.4**
向下转型引用时，如果执行时被引用的对象与转型运算符指定的类型不具有 is-a 关系，则会发生 ClassCastException。

如果第 46 行的 instanceof 表达式为 true，则第 49–56 行执行 BasePlusCommissionEmployee 对象所需的特殊处理。使用 BasePlusCommissionEmployee 变量 employee，第 52 行调用仅限子类的方法 getBaseSalary 和 setBaseSalary 以检索和更新员工的基本工资，并加上 10% 的涨幅。

## Calling earnings Polymorphically

第 59–60 行在 currentEmployee 上调用方法 earnings，它以多态方式调用相应子类对象的 earnings 方法。在第 59–60 行以多态方式获取 salaried Employee、HourlyEmployee 和 CommissionEmployee 的收入，与在第 20–25 行单独获取这些员工的收入产生相同的结果。第 59–60 行中为 BasePlusCommissionEmployee 获得的收入金额高于第 26–28 行中获得的金额，这是由于其基本工资增加了 10%。

## Getting Each Employee’s Class Name

第 64–67 行以 String 形式显示每个员工的类型。每个对象都知道自己的类，并可以通过 getClass 方法访问此信息，所有类都从类 Object 继承此方法。方法 getClass 返回类型为 Class（来自 java.lang 包）的对象，该对象包含有关对象类型的信息，包括其类名。第 66 行在当前对象上调用 getClass 以获取其类。getClass 调用的结果用于调用 getName 以获取对象的类名。

## Avoiding Compilation Errors with Downcasting

在前面的示例中，我们通过在第 49–50 行将 Employee 变量向下转型为 BasePlusCommissionEmployee 变量，避免了多个编译错误。如果从第 50 行删除转型运算符 (BasePlusCommissionEmployee) 并尝试将 Employee 变量 currentEmployee 直接赋值给 BasePlusCommissionEmployee 变量 employee，你将收到“incompatible types”编译错误。此错误表明，尝试将超类对象 currentEmployee 的引用赋值给子类变量 employee 是不允许的。编译器阻止此赋值，因为 CommissionEmployee 不是 BasePlusCommissionEmployee——is-a 关系仅适用于子类及其超类之间，反之则不然。

同样，如果第 52 行和第 56 行使用超类变量 currentEmployee 来调用子类方法 getBaseSalary 和 setBaseSalary，我们将在这些行收到“cannot find symbol”编译错误。通过超类变量尝试调用仅限子类的方法是不允许的——即使第 52 行和第 56 行仅在第 46 行的 instanceof 返回 true 以指示 currentEmployee 持有对 BasePlusCommissionEmployee 对象的引用时才执行。使用超类 Employee 变量，我们只能调用类 Employee 中存在的方法——earnings、toString 以及 Employee 的 get 和 set 方法。

> Software Engineering Observation 10.5 尽管实际调用的方法取决于变量所引用对象的运行时类型，但变量只能用于调用该变量类型的成员方法，编译器会对此进行验证。

## 10.6 Allowed Assignments Between Superclass and Subclass Variables

现在你已经看到一个以多态方式处理各种子类对象的完整应用程序，我们来总结一下使用超类和子类对象及变量可以做什么和不可以做什么。尽管子类对象也是超类对象，但这两个类仍然不同。如前面所讨论，子类对象可以视为其超类的对象。但是，由于子类可能拥有额外的仅限子类的成员，因此在没有显式转型的情况下，不允许将超类引用赋值给子类变量——这种赋值会使超类对象的子类成员未定义。

We’ve discussed three proper ways to assign superclass and subclass references to variables of superclass and subclass types:

- 1. 将超类引用赋值给超类变量很简单。
- 2. 将子类引用赋值给子类变量很简单。
- 3. 将子类引用赋值给超类变量是安全的，因为子类对象是其超类的对象。但是，超类变量只能用于引用超类成员。如果代码通过超类变量引用仅限子类的成员，编译器会报告错误。

## 10.7 final Methods and Classes

在 6.3 节和 6.10 节中，我们了解到可以将变量声明为 final 以指示它们在初始化后不能被修改——此类变量表示常量值。你还可以将方法参数声明为 final，以防止它们在方法体中被修改。也可以将方法和类声明为 final 修饰符。

### Final Methods Cannot Be Overridden

超类中的 final 方法不能在子类中被重写——这保证了层次结构中所有直接和间接子类都将使用 final 方法的实现。声明为 private 的方法是隐式 final 的，因为无法在子类中重写它们。声明为 static 的方法也是隐式 final 的。final 方法的声明永远不会改变，因此所有子类都使用相同的方法实现，并且对 final 方法的调用在编译时解析——这称为静态绑定。

### Final Classes Cannot Be Superclasses

final 类不能被扩展以创建子类。final 类中的所有方法都是隐式 final 的。类 String 是 final 类的一个示例。如果允许创建 String 的子类，则该子类的对象可以在期望 String 的任何地方使用。由于类 String 不能被扩展，使用 String 的程序可以依赖 Java API 中指定的 String 对象的功能。将类设为 final 还可以防止程序员创建可能绕过安全限制的子类。

We’ve now discussed declaring variables, methods and classes final, and we’ve emphasized that if something can be final it should be final—this is another example of the principle of least privilege. When we study concurrency in Chapter 23, you’ll see that final variables make it much easier to parallelize your programs for use on today’s multicore processors. For more insights on the use of final, visit

```
http://docs.oracle.com/javase/tutorial/java/IandI/final.html
```

> **Common Programming Error 10.5**
> 尝试声明 final 类的子类是一个编译错误。

> **Software Engineering Observation 10.6**
> 在 Java API 中，绝大多数类都没有声明为 final。这使得继承和多态成为可能。但是，在某些情况下，将类声明为 final 很重要——通常出于安全原因。此外，除非你仔细设计一个类以供扩展，否则应将类声明为 final 以避免（通常是微妙的）错误。

> **Software Engineering Observation 10.7**
> 虽然 final 类不能被扩展，但你可以通过组合来复用它们。

## 10.8 A Deeper Explanation of Issues with Calling Methods from Constructors

我们已经指出，不应从构造函数中调用可重写的方法。要理解原因，请回顾，当你构造子类对象时，子类构造函数首先会调用其直接超类中的一个构造函数。此时，子类构造函数体中任何子类实例变量初始化代码都尚未执行。如果超类构造函数随后调用子类重写的方法，则会执行子类版本。如果子类方法使用实例

