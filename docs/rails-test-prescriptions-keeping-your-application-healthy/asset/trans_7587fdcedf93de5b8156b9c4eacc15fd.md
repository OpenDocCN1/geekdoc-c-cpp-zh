

## 第 2 章

### Rails 测试基础

让我们从最基础的地方开始。对于 Rails 测试，基础就是构成 Rails 核心所提供测试设施的工具、约定和实践集合。Rails 基本测试功能由标准 Ruby 库 Test::Unit，加上 Rails 用于在项目中放置测试、向测试添加数据以及运行测试的标准机制组成。

本章将介绍构建 Rails 测试的所有基本功能。打好这个基础后，我们将在第 3 章 *编写你的第一个测试*（第 42 页）中，在 Rails 测试驱动开发流程中使用这些功能。

### 2.1  测试是什么？

单个测试是 Rails 测试中最基本的单元。在 Rails 中定义单个测试有两种方式，它们在功能上是等价的。在旧式风格中，任何名称以 test_ 开头的方法都被视为测试：

```ruby
def test_that_a_new_user_has_a_valid_name
  # test logic here
end
```

在较新的风格中（Rails 2.2 及更高版本），可以使用 test() 方法采用更具声明性的语法：

```ruby
test "that a new user has a valid name" do
  # test logic here
end
```

### 总会有一些版本混淆

关于我们讨论的不同软件版本，简短的回答是：默认情况下，使用 Rails 3.0.x、Test::Unit 1.3 和 Ruby 1.8.7（以及后来的 RSpec 2.x）。在 Rails 2.x 有实质性差异的地方，我会加以说明。在大部分情况下，Ruby 1.8.7 和 1.9.2 之间的差异不会对本书中的代码产生显著影响。

我们正在处理三个独立的实体，它们都正在主版本之间过渡。Rails 正在 2.x 版本流和 3.x 版本之间迁移。Ruby 语言版本 1.9.x 即将到来，而 Test::Unit 的最近一个分支让 1.3 和 2.0 版本在野外并存。

为了更具吸引力，Ruby 1.9.2 使用了一个名为 minitest 的不同默认测试库，它大多是 Test::Unit 1.3 更小、更快的替代品。然而，Ruby 1.9.2 保留了一个名为 Test::Unit 的模块，作为 minitest 的包装器，用于向后兼容。

就 Rails 而言，它消除了 minitest 和 Test::Unit 1.3 之间的差异，并在两者之上添加了自己的功能。就我们的目的而言，我们不需要担心这种差异，为了尽量减少混淆（恐怕太晚了？），我将继续将该库称为 Test::Unit。由于我大胆地假设你正在编写 Rails 应用程序，我不会纠结于 Rails 中和 Test::Unit 中的差异。Test::Unit 2.0 目前似乎没有多少拥护者，所以我将忽略它。

幕后，这两种定义将导致执行相同的测试。<sup>1</sup>

1. 一位 beta 读者指出，在测试名称中使用非 ASCII 字符可能会导致在某些环境中测试被忽略。

你不能只是把一个测试方法随便塞进任何类里。你编写的测试需要定义在 Test::Unit::TestCase 的子类中。Rails 提供了一个名为 ActiveSupport::TestCase 的通用子类。你会将 ActiveSupport::TestCase 用作任何 Rails 测试的父类。Rails 还为测试控制器和集成测试定义了 ActiveSupport::TestCase 的自己的子类。

### 2.2  测试中包含什么？

你想要的任何内容，后面跟一些断言。

在 Rails 内部进行测试时，整个 Rails 环境会在测试启动时自动加载，因此你的 Rails 应用程序的任何部分以及任何所需的插件或 gem 都可用。通常，特定的测试类与特定的应用程序类相关联，该测试类中的测试用于验证匹配应用程序类的行为。这是良好的实践，并由 Rails 中 Test::Unit 的结构强制执行。如果你发现自己在测试与测试绑定的类之外的功能，你可能应该重新考虑你的方法。

在每个测试中，你通常想要做四件事：

- 设置测试所需的数据。作为一般规则，为每个测试创建尽可能少的数据对象——这会让测试运行得更快。如果你发现自己创建了大量对象，这通常是一个迹象，表明你没有测试足够小的单元。

- 执行触发被测行为的操作。例如，在 Rails 控制器测试中，这通常是对控制器动作的调用。在模型测试中，这是对被测模型方法的调用。

- 执行一个或多个断言，以验证上一步触发的行为是否产生了预期的结果。这通常涉及对操作后系统状态进行断言，尽管另一种测试风格（将在第 7 章 *使用模拟对象*（第 101 页）中更详细地讨论）会在被测方法被调用时对应用程序的行为进行断言。无论哪种情况，这都是一个你需要小心做好的步骤——编写不当的断言可能会导致一个无法准确反映系统行为的测试。当行为正常工作时测试失败是不好的，但当底层行为已损坏时测试却通过则更糟。

- 拆卸在下一个测试运行前需要移除的任何数据结构。在 Rails 中，这一步很少需要，因为大部分主要的维护工作（例如重置数据库状态）都由框架处理。然而，有些测试工具需要一个拆卸语句，以保持每个单独的测试良好独立。

设置、拆卸和断言都从测试框架获得一些特殊结构。让我们先谈谈断言。原生的 Test::Unit 定义了大约二十种不同的方法，用于断言特定状态的存在或不存在。从程序员的角度来看，这些方法中最简单的是普通的 assert() 方法，它接受一个布尔参数。如果参数为 true，断言通过；如果参数为 false，断言失败，当前测试在该点停止执行。通常，你会将一个求值为布尔值的表达式作为 assert() 的参数，如下例所示，验证男人的腿应该有多长：

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert (User.leg.length == "long enough to reach the ground")
end
```

我在这里提一次，你可以将其应用到接下来几页讨论的所有断言中：assert() 和所有其他 Test::Unit 断言方法都接受一个可选的最后参数，即失败时显示的字符串消息。在大多数情况下，默认消息和生成的堆栈跟踪足以诊断失败，因此很少使用消息。

从用户角度来看，最简单的方法是 assert()，但在 Test::Unit 代码内部，几乎所有东西都是建立在 assert_block() 之上的，它接受一个无参数块，如果块求值为 true 则通过。

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_block { @user.leg.length == "long enough to reach the ground" }
end
```

最常用的断言是 assert_equal()，它接受两个参数：预期值和实际计算值。如果两个参数使用 Ruby 的 == 运算符相等，则该方法通过。

```ruby
test "ask abe the length of a man's legs" do
  @user = User.new
  assert_equal "long enough to reach the ground", @user.leg.length
end
```

虽然参数的顺序在功能上无关紧要，但失败时你收到的错误消息假设第一个参数是预期值，第二个参数是实际计算值。混淆两者会在你试图追踪失败测试时造成混淆。你可以使用相反的方法 assert_not_equal() 来否定此断言。

这些是最常用的断言，但 Test::Unit 还定义了少数其他断言。所有这些都接受一个可选的消息作为最后一个参数，我省略了它，因为我不希望你使用它。让我们分组来看：

- `assert_in_delta(expected, actual, delta)`
  
  类似于 `assert_equal()`，但用于浮点数。如果两个浮点数在彼此的 delta 值范围内，则通过。

- `assert_instance_of(klass, object)`
  `assert_kind_of(klass, object)`
  
  如果对象和类具有方法名称所暗示的关系，则通过。

- `assert_match(pattern, string)`
  `assert_no_match(pattern, string)`
  
  类似于 `assert_equal()`，但用于正则表达式。

- `assert_operator(left, operator, right)`
  
  我实际上从未在野外见过这个。如果左对象和右对象具有运算符所陈述的关系，则通过，例如 `assert_operator 6, <, 10`。使用 `send()` 将运算符发送到左操作数。

- `assert_nil(object)`
  `assert_not_nil(object)`
  
  冒被视为吹毛求疵的风险，这两个断言实际上应该不言而喻。

- `assert_raise(*args, &block)`
  `assert_nothing_raised(*args, &block)`
  
  正向方法的参数是一个异常类，如果关联的代码块引发该异常，则断言通过。负向方法如果代码块不引发异常则通过。负向方法不关心引发的是什么类型的异常。

- `assert_same(expected, actual)`
  `assert_not_same(expected, actual)`
  
  类似于 `assert_equal()`，但用于实际对象相等性。

