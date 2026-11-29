

## 文本重定义

一些较新的解释型语言为你提供了一种非常好的打破依赖的方式。当它们被解释时，方法可以即时重新定义。以下是Ruby语言中的一个示例：

```
# Account.rb
class Account
  def report_deposit(value)
    ...
  end

  def deposit(value)
    @balance += value
    report_deposit(value)
  end

  def withdraw(value)
    @balance -= value
  end
end
```

如果我们不希望report_deposit在测试中运行，可以在测试文件中重新定义它，并在重新定义之后放置测试：

```
# AccountTest.rb
require "rubygems"
require "Account"

class Account
  def report_deposit(value)
  end
end

# tests start here
class AccountTest < RUNIT::TestCase
  ...
end
```

需要注意的是，我们这里并不是重新定义整个Account类——只是重新定义report_deposit方法。Ruby解释器将Ruby文件中的所有行解释为可执行语句。class Account语句打开Account类的定义，以便可以向其中添加其他定义。def report_deposit(value)语句开始向打开的类添加定义的过程。Ruby解释器不关心该方法是否已经有定义，如果有，它只是替换它。

Ruby中的文本重定义有一个缺点。新方法会替换旧方法，直到程序结束。如果你忘记某个特定方法已被之前的测试重新定义，这可能会造成一些麻烦。

我们也可以在C和C++中使用预处理器进行文本重定义。要查看如何操作的示例，请参阅第4章“接缝模型”中的预处理接缝（33）示例。

### 步骤

要在Ruby中使用文本重定义，请执行以下步骤：

- 1. 确定包含你想要替换的定义的类。
- 2. 在测试源文件顶部添加一个require子句，指定包含该类的模块名称。
- 3. 在测试源文件顶部为你想要替换的每个方法提供替代定义。

*此页故意留空*

## 附录

### 重构

重构是改进代码的核心技术。重构的权威参考是Martin Fowler的书*重构：改进现有代码的设计*（Addison-Wesley, 1999）。你可以参考那本书，以获取有关在代码中已有测试时可以进行的重构类型的更多信息。

在本章中，我描述一种关键重构：*提取方法*。它应该让你了解在测试中进行重构所涉及的机制。

### 提取方法

在所有重构中，*提取方法*或许是最有用的。*提取方法*背后的理念是，我们可以系统地将大型现有方法拆分为更小的方法。这样做，我们使代码更易于理解。此外，我们通常可以重用这些片段，并避免在系统的其他区域重复逻辑。

> 在维护不善的代码库中，方法往往会变得越来越大。人们向现有方法添加逻辑，它们就继续增长。随着这种情况的发生，方法可能最终为其调用者执行两三件不同的事情。在病态情况下，它们可能最终执行几十或几百件。*提取方法*是这些情况下的补救措施。

当你想要提取一个方法时，首先需要一组测试。如果你有彻底测试某个方法的测试，可以使用以下步骤从中提取方法：

- 1. 确定你想要提取的代码，并将其注释掉。
- 2. 为新方法想一个名称，并将其创建为空方法。
- 3. 在旧方法中放置对新方法的调用。
- 4. 将你想要提取的代码复制到新方法中。
- 5. 依赖编译器（315）来找出你需要传递哪些参数以及需要返回哪些值。
- 6. 调整方法声明以容纳参数和返回值（如果有）。
- 7. 运行你的测试。
- 8. 删除被注释掉的代码。

### 提取方法

以下是Java中的一个简单示例：

```java
public class Reservation
{
  public int calculateHandlingFee(int amount) {
    int result = 0;

    if (amount < 100) {
      result += getBaseFee(amount);
    } else {
      result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
    }

    return result;
  }
  ...
}
```

else语句中的逻辑计算高级预订的处理费。我们需要在系统的其他地方使用该逻辑。与其重复代码，不如从这里提取它，然后在其他地方使用。

以下是第一步：

```java
public class Reservation
{
  public int calculateHandlingFee(int amount) {
    int result = 0;

    if (amount < 100) {
      result += getBaseFee(amount);
    } else {
      // result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
    }

    return result;
  }
  ...
}
```

我们想要调用新方法getPremiumFee，因此我们添加新方法及其调用：

```
public class Reservation
{
    public int calculateHandlingFee(int amount) {
        int result = 0;

        if (amount < 100) {
            result += getBaseFee(amount);
        } else {
            // result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
            result += getPremiumFee();
        }
        return result;
    }

    int getPremiumFee() {
        ...
    }
}
```

接下来，我们将旧代码复制到新方法中，看看是否能编译：

```
public class Reservation
{
    public int calculateHandlingFee(int amount) {
        int result = 0;

        if (amount < 100) {
            result += getBaseFee(amount);
        } else {
            // result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
            result += getPremiumFee();
        }
        return result;
    }

    int getPremiumFee() {
        result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
    }
    ...
}
```

不行。代码使用了未声明的名为result和amount的变量。因为我们只计算结果的一部分，所以可以直接返回计算出的值。我们也可以通过将amount作为参数传递给方法并将其添加到调用中来获取amount：

```
public class Reservation
{
    public int calculateHandlingFee(int amount) {
        int result = 0;

        if (amount < 100) {
            result += getBaseFee(amount);
        }
        else {
            // result += (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
            result += getPremiumFee(amount);
        }

        return result;
    }

    int getPremiumFee(int amount) {
        return (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
    }

    ...
}
```

现在我们可以运行测试，看看它们是否仍然有效。如果有效，我们可以回头删除被注释的代码：

```
public class Reservation
{
    public int calculateHandlingFee(int amount) {
        int result = 0;

        if (amount < 100) {
            result += getBaseFee(amount);
        }
        else {
            result += getPremiumFee(amount);
        }

        return result;
    }

    int getPremiumFee(int amount) {
        return (amount * PREMIUM_RATE_ADJ) + SURCHARGE;
    }

    ...
}
```

> 虽然这并非严格必要，但我喜欢将即将提取的代码注释掉；这样，如果我犯了错误且测试失败，我可以轻松回到之前的状态，使测试通过，然后再试一次。

我刚刚展示的示例只是进行提取方法的一种方式。当你有测试时，这是一个相对简单且安全的操作。如果你有重构工具，那就更容易了。你只需要选择方法的一部分并进行菜单选择。工具会检查该代码是否可以作为方法提取，并提示你输入新方法的名称。

*提取方法*是处理遗留代码的核心技术。你可以使用它来提取重复代码、分离职责并分解长方法。

提取方法

