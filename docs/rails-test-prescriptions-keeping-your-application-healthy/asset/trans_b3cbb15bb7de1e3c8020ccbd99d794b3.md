

现在，所有测试又都通过了。坦率地说，这正是让人对测试产生反感的事情：有时候，回头去修改那些旧测试似乎是一大堆琐碎工作。嗯，确实如此。有几种方法可以减少这种烦恼，同时保留测试优先带来的好处。

一个有用的技巧是保持编写测试和编写代码之间非常紧密的循环，并频繁运行测试套件（理想情况下，我们会使用 autotest 或类似的持续测试执行工具连续运行它，第 19.3 节，使用 Autotest，第 309 页）。循环越紧密，每次来回编写的代码行数越少，就越容易发现和追踪这些结构性测试问题。

其次，更具体地针对这类验证问题，使用某种工厂工具或通用设置方法来生成结构良好的默认数据，可以更轻松地使数据与不断变化的有效性定义保持同步。关于该主题的更多内容在第 6.4 节，使用工厂修复固件，第 86 页。

无论如何，修复旧数据是个干扰项：我们有一个更大的问题。记住，我们希望只有当今天和昨天都为空白时，状态才无效。我们需要编写几个后续测试来确认我们没有走得太远。测试放在 test/unit/status_report_test.rb 中。

```
Download huddle/test/unit/status_report_test.rb
```

```
test "a report with yesterday blank is valid" do
  actual = StatusReport.new(:today => "today", :yesterday => "")
  assert actual.valid?
end
```

```
test "a report with today blank is valid" do
  actual = StatusReport.new(:today => "", :yesterday => "yesterday")
  assert actual.valid?
end
```

哎呀。

```
1) Failure:
test_a_test_with_today_blank_is_valid(StatusReportTest)
[/test/unit/status_report_test.rb:36]:
<false> is not true.

2) Failure:
test_a_test_with_yesterday_blank_is_valid(StatusReportTest)
[/test/unit/status_report_test.rb:31]:
<false> is not true.
```

此时，我们想转向自定义验证，因为 Rails 提供的验证函数不能完全满足我们的需求。

将 app/models/status_report.rb 中的验证行替换为以下对普通 validate() 的调用及其关联方法：

```
Download huddle/app/models/status_report.rb

validate :validate_has_at_least_one_status
def validate_has_at_least_one_status
  if today.blank? && yesterday.blank?
    errors[:base] << "Must have at least one status set"
  end
end
```

我们又回到了通过状态。5 顺便说一句，这是本章中我们看到的第一个在 Rails 3 和 Rails 2 之间不同的代码行。前面的是 Rails 3 的写法。在 Rails 2 中，错误是通过 errors.add_to_base() 方法调用添加的。

关于测试什么以及何时测试，这里有几点说明：

- 这里的一般情况非常重要。始终尝试从两边测试边界。如果你在测试管理员应该看到某个链接，你也需要测试普通用户看不到它。只有当你的测试从两边覆盖需求边界时，才能对你的应用程序给出准确的图景。

- 虽然我们不需要专门测试 Rails 验证方法，但我们确实需要验证模型对象在某个状态下是无效的这种运行时行为。在严格的 TDD 过程中，正是有效性测试促使我们最初添加 Rails 验证方法。

- 是否回头添加控制器测试来验证无效对象的行为是一个悬而未决的问题。作为常规做法，我们使用模拟对象在控制器脚手架中插入一个通用测试来覆盖一般失败情况（在第 7 章，使用模拟对象，第 101 页中有详细说明），这意味着我们不需要为每一种可能的模型失败类型都回头测试控制器行为，当然，除非每个特定的失败实际上都规定了不同的控制器行为。

5. 一位早期的审稿人指出，这实际上可以使用核心 Rails 验证来完成，即一对带有 if 选项的 validates_presence_of 调用。

现在，这可能看起来是一大堆工作，因为我们以极其详细的方式经历了每一步。但实际上，每个这样的测试周期都非常快——对于像这样的相对简单的测试，在五到十五分钟范围内。

### 3.4 安全现在！

让我们来看看 Huddle 的登录和安全模型，它们使用 Devise gem。Devise 有自己的一套测试，所以我们不需要为登录和登出的基本行为编写测试。我们确实需要编写测试来覆盖应用程序特定安全模型的部分内容，即谁可以查看和编辑哪些不同的东西。假设我们的身份验证要求如下：

- 用户必须登录才能查看或创建状态报告。
- 用户必须始终选择一个当前项目。目前，任何用户都可以查看和创建任何项目上的状态报告。将用户分配给项目以后可能会发生，也可能不会。目前，我们不关心。
- 用户只能编辑自己的报告。同样，以后可能会有管理员功能，也可能没有；我们到时候再处理。

要在整个应用程序中强制执行 Devise 登录，我们需要在 ApplicationController 中添加以下内容。稍微偏离常规程序，我们将先在代码中实现强制登录。

```
Download huddle/app/controllers/application_controller.rb
before_filter :authenticate_user!
```

为什么不先做测试？这是因为大部分功能已经由 Devise 测试过了，而且身份验证模型非常基础且应用范围广泛。如果和当登录模型变得更复杂时（例如，如果有不需要登录的公开报告），我们就会开始添加一些测试。

尽管没有添加任何新测试，仅仅添加登录要求就突然导致大量测试失败。运行 rake，单元测试通过，但控制器测试……嗯：

```
15 tests, 0 assertions, 0 failures, 15 errors
```

测试失败全都归因于登录要求：每个控制器测试现在都被重定向到登录页面。我们希望所有测试都在活跃登录的上下文中进行。

为了让 Devise 与我们的测试配合良好，我们需要做两件事。首先，我们需要将以下行添加到 test/test_helper.rb 文件的底部。请注意，这位于测试助手文件中已定义的 ActiveSupport::TestCase 类 _外部_。

```
class ActionController::TestCase
  include Devise::TestHelpers
end
```

然后，在同一文件的 ActiveSupport::TestCase 声明体中，添加以下方法：

```
def login_as_one
  sign_in(users(:one))
end
```

在需要登录的两个控制器测试中（即 ProjectsControllerTest 和 StatusReportsControllerTest），将以下行放在类声明顶部的测试类内部：

- setup :login_as_one

这是我们第一次使用 Rails 2.2 及更高版本中实现的 setup/teardown 机制；你可以在第 2.5 节，测试运行时会发生什么？，第 34 页中更详细地了解该机制。login_as_one() 方法在控制器中的每个单独测试之前被调用，使用 Devise 提供的伪造用户登录机制。Setups 按声明顺序调用，这就是为什么我们不能只将此 setup 行放在测试助手中并只声明一次。如果我们尝试这样做，login_as_one() 方法会在实际控制器测试类的 setup 之前被调用。由于控制器测试 setup 尚未被调用，用于测试的 session 对象尚未创建，login_as_one() 方法会导致错误。

Devise 机制很简单。对 login_as_one() 的调用直接调用 Devise 的 sign_in()，它模拟一个假用户登录。

设置就绪后，测试再次通过。

