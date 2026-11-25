

- `assert_respond_to(object, method)`
  如果 `object.respond_to?(method)` 为 true，则通过。

- `assert_send(array)`
  一个非常奇怪的方法，它接受形如 `[receiver, method, argument_list]` 的数组，如果代码片段 `receiver.method(argument_list)` 为 true，则通过。

- `assert_throws(symbol, &block)`
  `assert_nothing_thrown(&block)`
  类似于 `assert_raise`，但针对 Ruby 很少使用的 catch/throw 机制。

## 2.3 安装和拆卸

让我们来看一对测试。具体的功能现在不重要；我们关心的是测试的结构：

```
test "a user should be able to see an update within the project" do
  fred = User.new(:name => "Fred")
  barney = User.new(:name => "Barney")
  project = Project.new(:name => "Project Runway")
  project.users << fred
  project.users << barney
  barney.create_status_report("I'm writing a test")
  assert_equal("I'm writing a test", fred.project_statuses[0].text)
end
```

```
test "a user should not be able to see from a different project" do
  fred = User.new(:name => "Fred")
  barney = User.new(:name => "Barney")
  project = Project.new(:name => "Project Runway")
  other = Project.new(:name => "Project Other")
  project.users << fred
  other.users << barney
  barney.create_status_report("I'm writing a test")
  assert_equal(0, fred.project_statuses.count)
end
```

这些测试共享一些通用代码。通用设置只有几行，但真实的测试集可能会有更多重复。你发现有问题的第一个信号是，设置代码可能已从一个测试复制粘贴到下一个测试。复制粘贴多行代码几乎总是一个提示，至少要考虑你在做什么，看看是否存在可以重构的共性。

使用 Test::Unit 管理重复设置的经典方法是将通用代码移动到 setup() 方法中，测试框架会在每个测试之前自动调用它：

```
def setup
  @fred = User.new(:name => "Fred")
  @barney = User.new(:name => "Barney")
  @project = Project.new(:name => "Project Runway")
  @project.users << fred
end

test "a user should be able to see an update from a friend" do
  @project.users << @barney
  @barney.update_status("I'm writing a test")
  assert_equal("I'm writing a test", @fred.project_statuses[0].text)
end

test "a user should not be able to see an update from a non-friend" do
  other = Project.new(:name => "Project Other")
  other.users << @barney
  @barney.update_status("I'm writing a test")
  assert_equal(0, @fred.project_statuses.count)
end
```

将通用设置代码移动到 setup() 方法可以解决几个问题。setup() 代码会在每个测试之前自动执行，保证每个测试在相同的环境中运行。此外，将设置移出测试方法，既能更容易地编写每个单独的测试，也能更容易地遵循每个测试的独特目的。关于 setup 方法是否真的更清晰，存在一些争议；也有一种观点认为，将任何内容移入 setup 方法会使测试更难以跟踪。一般来说，如果设置变得太复杂，你就会开始遇到问题——但在大多数模型和控制器测试中，你可以将通用设置保持得足够简单以保持清晰。

随着时间的推移，setup() 方法（如同任何初始化器一样）可能会变得杂乱，里面塞满了多个独立的小型设置。别忘了，在“不要重复你自己”的标语下方，还有一个标语写着“一个方法应该只做一件事”（缩写 AMSDEOT 远不如 DRY 朗朗上口）。² 一个混乱的 setup 方法违反了 AMSDEOT 原则。

2. 我也是 CAPITROAE 的大粉丝：“复制粘贴是万恶之源。”

Rails 2.2 为此带来了缓解，它将设置代码转换为块声明，类似于控制器中 before_filter() 的处理方式。在 Rails 2.2 中，你可以使用 setup() 调用来声明在设置期间运行的方法，并在测试类或 test/test_helper.rb 中放置类似这样的内容：

```
setup :setup_users
```

```
def setup_users
  @fred = User.new(:name => "Fred")
  @barney = User.new(:name => "Barney")
end
```

这尤其好的一点是——与 before 过滤器一样——你可以有多个设置块或方法，它们都会在每个测试之前执行：

```
setup :create_fred
setup :create_barney
```

```
def create_fred
  @fred = User.new(:name => "Fred")
end
```

```
def create_barney
  @barney = User.new(:name => "Barney")
end
```

设置方法按声明顺序执行。test/test_helper.rb 文件中的 setup() 调用总是会在实际测试文件中的任何方法之前声明并执行。你也可以将设置定义为一个块：

```
setup do
  User.create(:name => "Fred")
  User.create(:name => "Barney")
end
```

不过，在 Rails 2 中不推荐这样做，因为块内部是在类上下文中求值的——你可以初始化全局或类设置，但无法创建测试可访问的实例变量。在 Rails 3 中，块是在实例上下文中求值的。

有一种类似的机制来控制测试结束时的情况。teardown() 方法的声明规则与 setup() 相同：

```
teardown :reset_globals

def reset_globals
  #whatever
end
```

由于 Rails 在测试中处理数据库数据的回滚，在 Rails 测试中使用 teardown 并不常见。通常你会用它来重置 Rails 外部的第三方工具。例如，某些模拟对象包（如 FlexMock）要求在 teardown 时调用一个方法来重置对象状态。

你最终可能会在多个控制器或单元测试之间共享一个或多个基本设置方法。如果设置方法开始挤占 `test_helper.rb` 文件，你可以创建一个 `test/setup_methods.rb` 文件，其中包含一个模块，包含所有设置方法：

```ruby
module SetupMethods
  def setup_users
    fred = User.new(:name => "Fred")
    barney = User.new(:name => "Barney")
  end

  # put more setup methods here
end
```

然后测试类可以包含该模块，并将任何相关方法声明为设置：

```ruby
class UserTest < ActiveSupport::TestCase

  include SetupMethods
  setup :setup_users

  test "my test" do
  end
end
```

包含和 setup 调用也可以放在 `test/test_helper.rb` 文件中。

## 2.4 在 Rails 中可以测试什么？

测试 Rails 应用程序时，Rails 根据被测试的类指定了测试的默认位置。所有 Rails 测试都放在应用程序的 test 目录中。Rails 假设控制器和模型与其测试文件之间存在一致的关系。这使得知道将新测试放在哪里变得容易，并使外部工具（如 autotest，参见第 19.3 节，*使用 Autotest*，第 309 页）能够在应用程序文件更改时知道运行哪些测试。你可以在下一页的图 2.1 中看到 Rails 应用程序的 app 目录及其关联的测试目录。

![](img/b5d1ad26fb7b499c4df4d2a46566437c_32_0.png)

图 2.1：目录比较

Rails 模型的测试位于 test/unit 目录中。每个测试都以其模型命名，因此按照惯例，测试文件 test/unit/user_test.rb 包含类 UserTest，并预期涵盖 app/models/user.rb 中的 Rails 模型文件。在 Rails 2.0 及更高版本中，单元测试是 Rails ActiveSupport 类 ActiveSupport::TestCase 的子类，而该类又是 Ruby 标准库类 Test::Unit::TestCase 的子类。当你使用 Rails 生成器创建模型时，相关的单元测试类也会为你创建。

功能测试和 Rails 控制器也有类似的关系。Rails 控制器的测试位于 test/functional 目录中。文件 app/controllers/users_controller.rb 包含类 UsersController。该类的测试位于 test/functional/users_controller_test.rb，测试类名为 UsersControllerTest。在当前版本的 Rails 中，所有控制器测试都是 Rails 类 ActionController::TestCase 的子类，而该类又是与模型使用的同一 ActiveSupport::TestCase 的子类。每当你使用包含控制器的三四个标准 Rails 生成器之一创建控制器时，都会为你创建一个关联的功能测试文件。（在 Rails 2.3 及更高版本中，还会为帮助程序模块创建测试文件，并存储在 test/unit/helpers 中。）

Rails 还会创建一个名为 test/test_helper.rb 的文件，其中包含所有测试共有的功能和设置。此文件被

