

无论您的语言使用哪种方案来解析引用，通常都可以利用它来替换程序的片段。让我们来看看 Java 的情况。这里有一个名为 FitFilter 的小类：

```
package fitness;

import fit.Parse;
import fit.Fixture;

import java.io.*;
import java.util.Date;

import java.io.*;
import java.util.*;

public class FitFilter {
  public String input;
  public Parse tables;
  public Fixture fixture = new Fixture();
  public PrintWriter output;

  public static void main( String argv[] ) {
    new FitFilter().run(argv);
  }

  public void run( String argv[] ) {
    args(argv);
    process();
    exit();
  }

  public void process() {
    try {
      tables = new Parse(input);
      fixture.doTables(tables);
    } catch (Exception e) {
      exception(e);
    }
    tables.print(output);
  }
  ...
}
```

在这个文件中，我们导入了 fit.Parse 和 fit.Fixture。编译器和 JVM 如何找到这些类？在 Java 中，您可以使用 classpath 环境变量来确定 Java 系统在哪里查找这些类。您实际上可以创建同名类，将它们放入不同的目录，并修改 classpath 以链接到不同的 fit.Parse 和 fit.Fixture。虽然在生产代码中使用此技巧会令人困惑，但在测试时，它可以是一种非常方便的打破依赖的方式。

> 假设我们想为测试提供一个不同版本的 Parse 类。接缝点在哪里？
> 接缝点是 process 方法中的 new Parse 调用。
> 使能点在哪里？
> 使能点是 classpath。

这种动态链接可以在许多语言中实现。在大多数语言中，都有某种方法来利用链接接缝。但并非所有链接都是动态的。在许多旧语言中，几乎所有链接都是静态的；它在编译后只发生一次。

许多 C 和 C++ 构建系统执行静态链接以创建可执行文件。使用链接接缝的最简单方法通常是为要替换的任何类或函数创建一个单独的库。这样做时，您可以修改构建脚本，在测试时链接到这些库而不是生产库。这可能需要一些工作，但如果您的代码库中充斥着对第三方库的调用，这可能会有所回报。例如，想象一个包含大量嵌入式图形库调用的 CAD 应用程序。以下是一些典型代码的示例：

```
void CrossPlaneFigure::render()
{
// draw the label
drawText(m_nX, m_nY, m_pchLabel, getCIplen());
drawLine(m_nX, m_nY, m_nX + getCIplen(), m_nY);
drawLine(m_nX, m_nY, m_nX, m_nY + getDropLen());
if (m_bShadowBox)
{
drawLine(m_nX + getCIplen(), m_nY,
m_nX + getCIplen(), m_nY + getDropLen());
drawLine(m_nX, m_nY + getDropLen(),
m_nX + getCIplen(), m_nY + getDropLen());
}
// draw the figure
for (int n = 0; n < edges.size(); n++) {
...
}
}
```

这段代码对图形库进行了许多直接调用。不幸的是，真正验证这段代码是否按预期工作的唯一方法，是在重绘图形时查看计算机屏幕。在复杂的代码中，这相当容易出错，更不用说枯燥了。一种替代方案是使用链接接缝。如果所有绘图函数都属于某个特定库，您可以创建与应用程序其余部分链接的存根版本。如果您只关心分离依赖关系，它们可以只是空函数：

```
void drawText(int x, int y, char *text, int textlength)
{
}
```

```
void drawLine(int firstX, int firstY, int secondX, int secondY)
{
}
```

如果函数返回值，您必须返回某个东西。通常，表示成功或类型默认值的代码是一个不错的选择：

```
int getStatus()
{
    return FLAG_OKAY;
}
```

图形库的情况有些不典型。它成为这种技术良好候选者的一个原因是，它几乎是一个纯粹的“告知”接口。您发出函数调用来指示它们做某事，并且并没有索取太多信息。索取信息很困难，因为在尝试测试您的代码时，默认值通常不是应该返回的正确内容。

分离通常是使用链接接缝的一个原因。您也可以进行感知；这只需要多花一点工作。在我们刚刚伪造的图形库的情况下，我们可以引入一些额外的数据结构来记录调用：

```
std::queue<GraphicsAction> actions;
```

```
void drawLine(int firstX, int firstY, int secondX, int secondY)
{
    actions.push_back(GraphicsAction(LINE_DRAW,
        firstX, firstY, secondX, secondY));
}
```

有了这些数据结构，我们可以在测试中感知函数的效果：

```
TEST(simpleRender, Figure)
{
    std::string text = "simple";
    Figure figure(text, 0, 0);

    figure.renderer();
    LONGS_EQUAL(5, actions.size());
}
```

```
GraphicsAction action;
action = actions.pop.front();
LONGS_EQUAL(LABEL_DRAW, action.type);

action = actions.pop.front();
LONGS_EQUAL(0, action.first());
LONGS_EQUAL(0, action.first());
LONGS_EQUAL(text.size(), action.second());
}
```

我们可以用来感知效果的方案可能会变得相当复杂，但最好是从一个非常简单的方案开始，并允许它只变得足够复杂以解决当前的感知需求。

链接接缝的使能点始终位于程序文本之外。有时它位于构建或部署脚本中。这使得链接接缝的使用有些难以察觉。

> 使用提示
> 如果您使用链接接缝，请确保测试环境和生产环境之间的差异很明显。

## 对象接缝

对象接缝基本上是面向对象编程语言中最有用的接缝。需要认识的根本点是，当我们查看面向对象程序中的调用时，它并不定义实际将执行哪个方法。让我们来看一个 Java 示例：

```
cell.Recalculate();
```

当我们查看这段代码时，似乎必须有一个名为 Recalculate 的方法在我们进行该调用时执行。如果程序要运行，必须有一个该名称的方法；但事实是，可能有不止一个：

![](img/2c3232c7e7bbc3c19011dd22ad42a873_63_0.png)

图 4.1 单元格层次结构。

这行代码将调用哪个方法？
cell.Recalculate();

如果不知道 cell 指向哪个对象，我们就不知道。它可能是 ValueCell 的 Recalculate 方法，也可能是 FormulaCell 的 Recalculate 方法。它甚至可能是某个不继承自 Cell 的类的 Recalculate 方法（如果是这种情况，为该变量使用 cell 这个名称就特别残忍了）。如果我们可以在不更改周围代码的情况下更改该行代码中调用的 Recalculate，那么该调用就是一个接缝。

在面向对象语言中，并非所有方法调用都是接缝。以下是一个不是接缝的调用示例：

```
public class CustomSpreadsheet extends Spreadsheet
{
    public Spreadsheet buildMasterSheet()
    {
        ...
        Cell cell = new FormulaCell(this, "A1", "=A2+A3");
        ...
        cell.Recalculate();
        ...
    }
    ...
}
```

在这段代码中，我们创建一个单元格，然后在同一个方法中使用它。Recalculate 的调用是对象接缝吗？不是。没有使能点。我们无法更改调用哪个 Recalculate 方法，因为选择取决于单元格的类。单元格的类在创建对象时决定，我们无法在不修改方法的情况下更改它。

如果代码如下所示呢？

```
public class CustomSpreadsheet extends Spreadsheet
{
public Spreadsheet buildMasterSheet(Cell cell) {
...
cell.Recalculate();
...
}
...
}
```

现在 buildMasterSheet 中对 cell.Recalculate 的调用是接缝吗？是的。我们可以在测试中创建一个 CustomSpreadsheet，并使用我们想要的任何类型的 Cell 调用 buildMasterSheet。最终，我们将改变 cell.Recalculate 调用的行为，而无需更改调用它的方法。

使能点在哪里？
在这个示例中，使能点是 buildMasterSheet 的参数列表。我们可以决定传递什么类型的对象，并按我们想要的任何方式更改 Recalculate 的行为以进行测试。

好吧，大多数对象接缝都很简单。这里有一个棘手的问题。在这个版本的 buildMasterSheet 中，对 Recalculate 的调用是否存在对象接缝？

```
public class CustomSpreadsheet extends Spreadsheet
{
public Spreadsheet buildMasterSheet(Cell cell) {
...
Recalculate(cell);
...
}

private static void Recalculate(Cell cell) {
...
}
...
}
```

Recalculate 方法是一个静态方法。buildMasterSheet 中对 Recalculate 的调用是接缝吗？是的。我们不必编辑 buildMasterSheet 来更改该调用处的行为。如果我们删除 Recalculate 上的 static 关键字，并将其改为 protected 方法而不是 private 方法，我们可以在测试期间对其进行子类化和覆盖：

```
public class CustomSpreadsheet extends Spreadsheet
{
public Spreadsheet buildMasterSheet(Cell cell) {
...
Recalculate(cell);
...
}
...
```

