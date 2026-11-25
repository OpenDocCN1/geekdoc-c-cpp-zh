

```ruby
quentin_session.post("sessions/create", :login => "quentin",
                    :password => "monkey")
quentin_session.post("messages/send", :to => users(:aaron))
aaron_session.post("sessions/create", :login => "aaron",
                   :password => "monkey")
aaron_session.post("messages/show")
assert_equal(1, aaron_session.assigns(:messages))
end
```

每个会话都由其自身的 post() 或 get() 消息及其自身的一组实例变量来定位。在此示例中，我们测试 Quentin 创建的消息是否出现在 Aaron 的消息队列中；在实际测试中，你可能会进行一些稍微详细的测试，但同样，这里的重点是确保整个流程正常工作——测试 show 控制器动作是否正确显示消息是控制器和视图测试的工作。

你也可以使用块调用 open_session()，在这种情况下，创建的会话是块的参数：

```ruby
test "user interaction" do
  open_session do |quentin_session|
    quentin_session.post("sessions/create", :login => "quentin",
                         :password => "monkey")
    quentin_session.post("messages/send", :to => users(:aaron))
  end
end
```

请注意，open_session() 调用在块求值后仍然返回会话对象，这意味着即使在块关闭后，也可以将会话存储在变量中，以便对其进行进一步调用。

使用块样式的明显缺点是多个会话重叠时比较笨拙。如果有明显的优势，我还没有看到。

当你想要将那些较短的辅助方法与会话集成时，事情变得有趣起来——为多个会话对象需要执行的交互提供快捷方式显然很有用。有一些不同的建议使用各种元编程技巧将辅助方法注入到会话对象中。例如，Rails API 文档将 open_session() 调用放在 login() 方法内部。

在单独模块中定义的辅助方法通过以 extend 调用开头块来注入到会话中，类似于以下内容：

```ruby
module MyAssertionModule
  def message(to)
    post("/messages/send", :to => to)
  end
end

def login(un, pw)
  open_session do |s|
    s.extend(MyAssertionModule)
    # more stuff, including actually making a login request
  end
end

test "trying logins" do
  quentin_session = login("quentin", "monkey")
  aaron_session = login("aaron", "monkey")
  quentin_session.message(users(:aaron))
end
```

由于 open_session() 返回会话，并且它是方法中的最后一个表达式，login() 方法返回一个已完全登录并准备好接受更多调用的会话。这种机制的好处在于，断言模块中的辅助方法可以将会话作为隐式 self() 使用，因此辅助方法中的调用可以采用 get 'login' 的形式，而不是 session.get 'login'。

尽管如此，尽管我通常热爱 Ruby 和元编程的一切，但我仍觉得这有点笨拙。如果你想做一些更直接的事情，我不会抱怨，例如：

```ruby
def login_as(session, un, pw)
  session.post("/session/new", :username => un, :password => pw)
end

def message_from(session, to)
  session.post("/messages/send", :to => to)
end

test "trying logins" do
  quentin_session = open_session
  aaron_session = open_session
  login_as(quentin_session, "quentin", "monkey")
  login_as(aaron_session, "aaron", "monkey")
  message_from(quentin_session, aaron_session)
end
```

## 13.5 何时使用集成测试

本书这一部分中的测试工具——Rails 集成测试、Webrat、Capybara 和 Cucumber——旨在在高于单元测试的级别上工作。当你使用这些工具来验证在其他地方进行单元测试的组件之间的交互时，它们效果最佳。Cucumber 具有自然语言语法，非常适合客户或其他非开发人员创建或批准验收测试场景的情况。集成测试更多地作为开发人员工具有用，尽管 Webrat 和 Capybara 确实使指定交互的语法更容易编写和阅读。这三种测试工具也可作为“黑盒”测试很有用，在这种情况下，你仅通过 URL 请求与应用程序交互，并仅评估应用程序响应。黑盒测试在测试旧代码时可能很有帮助，因为测试不依赖于代码的实际结构。

集成测试或验收测试应用于覆盖应用程序中任何具有多个步骤、基于先前创建的会话数据或以其他方式跨越多个用户操作的过程。诀窍是将这些测试集成到你的 TDD 流程中。通常，此级别的集成测试相对于功能的 TDD 测试要么先写，要么后写。当先写时，它们可以作为验收测试，并以 TDD 方式驱动编码——失败的验收测试会触发常规 TDD 流程，使验收测试通过。当后写时，集成测试往往不会驱动新代码，因为它们正在验证应该已经可以工作的 TDD 创建组件之间的交互。

Rails 集成测试提供了跨多个用户会话测试应用程序行为的最简单的方法——它们是在测试中模拟多个用户访问网站的唯一简单方法。

# 第 14 章

## 使用 Webrat 和 Capybara 编写更好的集成测试

Webrat 由 Seth Fitzsimmons 创建，由 Brian Helmkamp 维护，可用于使验收测试——即将应用程序视为黑盒的测试——更容易编写和执行。到现在，你知道我抗拒不了一个好的命名故事；Webrat 中的“RAT”是 Ruby Acceptance Testing 的缩写。当 Jonas Nicklas 创建一个库来增强 Webrat 作为验收工具时，他延续了啮齿动物主题，并将他的库命名为 *Capybara*。

虽然 Webrat 和 Capybara 经常与 Cucumber 一起使用，但它们可以支持普通的 Rails 集成测试，并提供更具表现力、易于阅读的语法。此外，同一测试可以在 Rails 环境中以无界面模式运行，并且通过更改驱动程序，还可以使用 Selenium 等基于浏览器的测试环境运行。Capybara 还允许你使用 Celerity 和 Culerity gem 在不打开实际浏览器窗口的情况下测试 JavaScript 场景。

Webrat 和 Capybara 非常相似。事实上，如果要相信网络上的传闻（说实话，互联网什么时候撒过谎呢？），那么在你读到这本书时，这两者很可能已经合并为一个项目。出于本章的目的，我将把它们视为或多或少已经合并，并在差异出现时指出两者之间的区别。

## 14.1 安装 Webrat 和 Capybara

Webrat 和 Capybara 都与测试框架无关，可在 Rails 中用于 Test::Unit/Shoulda、RSpec 和 Cucumber。（在 Rails 之外，它们也适用于 Merb 和 Sinatra，但那不是我们目前关注的重点。）

将其中任意一个作为 gem 安装：

```
$ sudo gem install webrat
$ sudo gem install capybara
```

这两种工具都依赖于 Nokogiri XML 解析器。如果你使用的是 Ubuntu Linux，可能需要运行以下命令才能正确安装 Nokogiri。在 Mac OS X 上安装 Capybara 有时需要使用名为 libffi 的库，可以使用 MacPorts 通过命令 sudo port install libffi 进行安装。¹

```
$ sudo apt-get install libxslt1-dev libxml2-dev
```

安装 Webrat 后，如果你在 Cucumber 之外使用 Webrat，需要将一些设置代码放在 test/test_helper.rb 文件中：

```ruby
Webrat.configure do |config|
  config.mode = :rails
end
```

请注意，此代码位于 TestCase 类结构之外。

Capybara 的默认设置更简单。如果你在 Cucumber 之外使用 Capybara，需要以下内容：

```
require 'capybara'
require 'capybara/dsl'
```

然后，在使用 Capybara 命令的模块或类中，你需要一个 include Capybara 调用。

Cucumber 方面，会自动检测应用程序中安装了哪个库，并生成相应的安装和支持代码。你也可以在生成 Cucumber 的初始支持文件时做出该决定。

1. 假设你已安装 MacPorts。参见 http://www.macports.org。

