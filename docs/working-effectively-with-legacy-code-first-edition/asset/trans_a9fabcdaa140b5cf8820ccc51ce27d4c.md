
- 5. 创建一个测试子类，并修改你的测试，以便尝试实例化它。
- 6. 构建你的测试以验证你可以实例化新类。

## 使用函数指针替换函数

当你需要在过程式语言中打破依赖时，你没有面向对象语言那么多选择。你不能使用封装全局引用（339）或子类化并覆盖方法（401）。所有这些选项都已关闭。你可以使用链接替换（377）或定义补全（337），但通常对于较小的依赖打破场景来说，它们大材小用。使用函数指针替换函数是支持函数指针的语言中的一种替代方案。最著名的支持此功能的语言是 C。

不同团队对函数指针有不同的看法。在某些团队中，它们被视为极其不安全，因为可能会损坏其内容并最终通过内存中的某个随机区域进行调用。在其他团队中，它们被视为一种有用的工具，需要谨慎使用。如果你更倾向于“谨慎使用”这一派，你可以分离那些否则困难或不可能分离的依赖。

首先，让我们看看函数指针在其自然环境中的样子。以下示例显示了 C 中几个函数指针的声明以及通过它们的几次调用：

```c
struct base_operations
{
    double (*project)(double, double);
    double (*maximize)(double, double);
};

double default_projection(double first, double second) {
    return second;
}

double maximize(double first, double second) {
    return first + second;
}

void init_ops(struct base_operations *operations) {
    operations->project = default_projection;
    operations->maximize = default_maximize;
}

void run_tesselation(struct node *base,
                     struct base_operations *operations) {
    double value = operations->project(base->first, base->second);
    ...
}
```

使用函数指针，你可以进行一些非常简单的基于对象的编程，但打破依赖时它们有多有用？考虑这个场景：

你有一个网络应用程序，将数据包信息存储在在线数据库中。你通过类似这样的调用与数据库交互：

```c
void db_store(
    struct receive_record *record,
    struct time_stamp receive_time);
struct receive_record *db_retrieve(time_stamp search_time);
```

我们可以使用链接替换（377）来链接到这些函数的新实现，但有时链接替换会导致非平凡的构建更改。我们可能不得不拆分库以分离出我们想要伪造的函数。更重要的是，链接替换带来的接合点并不是你希望在生产代码中利用来变化行为的那种。如果你想让代码可测试，并提供灵活性，例如，变化你的代码可以与之通信的数据库类型，使用函数指针替换函数可能很有用。让我们逐步了解：

首先，我们找到要替换的函数的声明。

```c
// db.h
void db_store(struct receive_record *record,
              struct time_stamp receive_time);
```

然后，我们声明一个同名的函数指针。

```c
// db.h
void db_store(struct receive_record *record,
              struct time_stamp receive_time);

void (*db_store)(struct receive_record *record,
                 struct time_stamp receive_time);
```

### 现在我们重命名原始声明

```c
// db.h
void db_store_production(struct receive_record *record,
                         struct time_stamp receive_time);
```

```c
void (*db_store)(struct receive_record *record,
                 struct time_stamp receive_time);
```

然后，我们在 C 源文件中初始化指针：

```c
// main.c
extern void db_store_production(
    struct receive_record *record,
    struct time_stamp receive_time);

void initializeEnvironment() {
```

## 使用函数指针替换函数

```c
db_store = db_store_production;
...
}
int main(int ac, char *av) {
    initializeEnvironment();
    ...
}
```

现在，我们找到 db_store 函数的定义并将其重命名为 db_store_production。

```c
// db.c
void db_store_production(
    struct receive_record *record,
    struct time_stamp receive_time) {
    ...
}
```

现在我们可以编译和测试了。

有了函数指针，测试可以提供用于感知或分离的替代定义。

> 使用函数指针替换函数是打破依赖的好方法。其中一件好事是，它完全在编译时发生，因此对构建系统的影响最小。但是，如果你在 C 中使用此技术，请考虑升级到 C++，以便你可以利用 C++ 提供的所有其他接合点。在撰写本文时，许多 C 编译器提供开关以允许你进行混合 C 和 C++ 编译。当你使用此功能时，你可以慢慢将 C 项目迁移到 C++，先只处理你关心打破依赖的文件。

### 步骤

要使用函数指针替换函数，请执行以下操作：

- 1. 找到要替换的函数的声明。
- 2. 在每个函数声明之前创建同名的函数指针。
- 3. 重命名原始函数声明，使其名称与你刚刚声明的函数指针不同。
- 4. 在 C 文件中将指针初始化为旧函数的地址。
- 5. 运行构建以查找旧函数的实现。将它们重命名为新函数名称。

## 使用 getter 替换全局引用

当你想要独立处理代码片段时，全局变量可能是个真正的麻烦。关于这一点，我在这里就说到这里了。我在 Introduce Static Setter (372) 的介绍中有一篇相当完整的反对全局变量的牢骚。我就不在此重复了。

在类中绕过对全局变量的依赖的一种方法是为每个全局变量在类中引入 getter。有了 getter，你可以子类化并覆盖方法（401）来让 getter 返回适当的内容。在某些情况下，你甚至可能使用提取接口（362）来打破对全局变量所在类的依赖。以下是 Java 中的示例：

```java
public class RegisterSale
{
  public void addItem(Barcode code) {
    Item newItem =
      Inventory.getInventory().itemForBarcode(code);
    items.add(newItem);
  }
  ...
}
```

在这段代码中，Inventory 类被当作全局变量访问。“等等！”我听到你说。“全局变量？这只是对类中静态方法的调用。”就我们的目的而言，这算作全局变量。在 Java 中，类本身是一个全局对象，并且它似乎必须引用某些状态才能完成其工作（根据条形码返回项目对象）。我们能否使用使用 getter 替换全局引用来绕过这一点？让我们试试。

首先，我们编写 getter。请注意，我们将其设为 protected，以便在测试中可以覆盖它。

```java
public class RegisterSale
{
  public void addItem(Barcode code) {
    Item newItem = Inventory.getInventory().itemForBarcode(code);
    items.add(newItem);
  }

  protected Inventory getInventory() {
    return Inventory.getInventory();
  }
  ...
}
```

然后，我们将每个对全局变量的访问替换为对 getter 的调用。

```java
public class RegisterSale
{
    public void addItem(Barcode code) {
        Item newItem = getInventory().itemForBarcode(code);
        items.add(newItem);
    }

    protected Inventory getInventory() {
        return Inventory.getInventory();
    }
}
...
```

现在，我们可以创建一个可用于测试的 Inventory 子类。因为 Inventory 是单例，我们必须将其构造函数设为 protected 而不是 private。完成之后，我们可以像这样对其进行子类化，并在测试中放入任何我们想要用于将条形码转换为项目的逻辑。

```java
public class FakeInventory extends Inventory
{
    public Item itemForBarcode(Barcode code) {
    ...
    }
}
```

现在，我们可以编写将在测试中使用的类。

```java
class TestingRegisterSale extends RegisterSale
{
    Inventory inventory = new FakeInventory();

    protected Inventory getInventory() {
        return inventory;
    }
}
```

### 步骤

要使用 getter 替换全局引用，请执行以下操作：

- 1. 识别要替换的全局引用。
- 2. 为全局引用编写一个 getter。确保该方法的访问保护级别足够宽松，以便你能够在子类中覆盖 getter。
- 3. 将对全局变量的引用替换为对 getter 的调用。
- 4. 创建一个测试子类并覆盖 getter。
