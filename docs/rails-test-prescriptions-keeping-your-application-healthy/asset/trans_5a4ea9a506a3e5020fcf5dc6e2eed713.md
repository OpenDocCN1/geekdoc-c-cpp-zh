

should() 调用位于块中。如前面第 2 行所示，me.name 被调用，因为 me 是主语，而 .name 是 its() 的参数。因此，该块等效于 me.name.should == 'Noel'。

如果参数是字符串。RSpec 假设该字符串是由点分隔的一系列方法名。它将这些方法应用于主语，并将最终结果用作块中 should() 的接收器。在第 3 行，该块实际上等效于 { me.friends.first.name.should == 'Erin' }。8 诚然，这有一种“雾里看花”的意味。不过，由于我们讨论的是基于先前定义的主语的隐式接收器，我认为这种风格很有用，是对对象进行简单断言的简洁方式。

RSpec 的主语还有一招。如果你觉得我们已经有点太深入“魔法领域”了，或许最好别看了。如果 describe() 的参数是一个类而不是字符串，且该类有一个可以无参数调用的 initialize() 方法，并且 describe 块中没有显式定义的主语，那么（且只有那么），该类的一个新实例将被用作隐式主语。你可以针对隐式主语使用 its()：

```ruby
describe User do
  it { should be_valid }
  it { should be_friendless }
  its(:name) { should be_nil }
end
```

在大多数情况下，隐式主语走得有点太远，读起来可能过于晦涩。话虽如此，它与 Shoulda 匹配器配合得非常好，在被测试的类已经有无参数构造函数且对该默认状态有简单规范的情况下，适度使用这种方式是有意义的。

## 12.3 RSpec 与 Rails

RSpec 本身并非专属于 Rails。不过，rspec-rails 插件为 RSpec 核心提供了若干扩展，旨在将 RSpec 与 Rails 集成。你将获得以下内容：

- Rails 生成器，用于创建 RSpec 骨架文件，而非 Test::Unit 文件。在 Rails 3 中，如果安装了 RSpec，这些生成器会由 Rails 自动调用；在 Rails 2 中，它们是一组独立的生成器，你需要使用它们来代替 Rails 默认生成器。
- 针对 Rails 定制的示例组类，会自动与文件所在的特定 RSpec 目录关联。因此，spec/controllers 目录下的文件会自动具备 RSpec 控制器功能。
- 针对每个示例组中特定 Rails 功能的匹配器。在大多数情况下，这些匹配器是 Rails 断言的封装。

在此代码示例中，我按照附录 A（第 321 页）中的步骤重新创建了 Huddle 应用程序，一直做到附录指出需要安装 RSpec 的那一点。此时，将以下内容添加到你的 Bundler Gemfile 中——记住，我们使用的是 Rails 3 和 RSpec 2.9：

```ruby
group :development, :test do
  gem 'rspec-rails', ">= 2.0.0"
end
```

RSpec 需要放在 test 组中，因为它是测试工具；同时也需要放在 development 组中，以便在开发过程中从命令行访问它定义的生成器。

此时，如果你继续进行 Devise 设置，将看到一个由 RSpec 生成的测试文件：

```text
% rails generate devise:install
% rails generate devise User
  invoke  active_record
  create    app/models/user.rb
  invoke    rspec
  create      spec/models/user_spec.rb
  inject  app/models/user.rb
  create  db/migrate/20100822050454_devise_create_users.rb
  route  devise_for :users
```

生成的 user_spec.rb 文件内容不多，但请注意，Rails 自动将其交给 RSpec 来创建。通过重新创建 Huddle 资源（输出已编辑，仅显示 RSpec 部分），我们可以获得一组更有趣的样板测试。

```text
% rails generate scaffold project name:string
      invoke  rspec
      create  spec/controllers/projects_controller_spec.rb
      create  spec/views/projects/edit.html.erb_spec.rb
      create  spec/views/projects/index.html.erb_spec.rb
      create  spec/views/projects/new.html.erb_spec.rb
      create  spec/views/projects/show.html.erb_spec.rb
      invoke  helper
      create  spec/helpers/projects_helper_spec.rb
      create  spec/routing/projects_routing_spec.rb
      invoke  rspec
      create  spec/requests/projects_spec.rb
```

同样，对于状态报告：

```text
% rails generate scaffold status_report project:references \
  user:references yesterday:text today:text status_date:date
      invoke  rspec
      create  spec/controllers/status_reports_controller_spec.rb
      create  spec/views/status_reports/edit.html.erb_spec.rb
      create  spec/views/status_reports/index.html.erb_spec.rb
      create  spec/views/status_reports/new.html.erb_spec.rb
      create  spec/views/status_reports/show.html.erb_spec.rb
      invoke  helper
      create  spec/helpers/status_reports_helper_spec.rb
      create  spec/routing/status_reports_routing_spec.rb
      invoke  rspec
      create  spec/requests/status_reports_spec.rb
```

RSpec 生成的文件与 Test::Unit 略有不同。最显著的是，控制器、视图和路由规格都放在单独的文件中。让我们来浏览一下 RSpec 的 Rails 功能，并逐步讲解样板测试。

### RSpec 与模型

让我们从模型测试开始，因为模型生成的文件最短。以下是 Huddle 状态报告的文件：

```ruby
require 'spec_helper'

describe StatusReport do
  pending "Add some examples to (or delete) #{__FILE__}"
end
```

好吧，这非常短。事实上，它几乎什么都不做。

RSpec 为 ActiveRecord 提供了三个自定义匹配器：一个用于类，两个用于实例。快速测验！我将在这里运行它们，然后我们都可以猜猜它们的作用：

```ruby
StatusReport.should have(1).record
StatusReport.should have(5).records

a_report.should have(:no).errors_on(:yesterday)
a_report.should have(1).error_on(:today)

a_report.should be_a_new(StatusReport)
```

时间到。have(x).record 结构用于测试该模型的数据库表中有多少行；基本上，它等同于 StatusReport.all.size == x。errors_on() 匹配器用于测试附加到给定属性的 ActiveRecord 验证错误。be_a_new() 匹配器在实例是提供的类的未保存实例时返回 true。你最常见的用法可能是判断控制器是否根据用户的创建请求正确保存了模型。

RSpec 还提供了一种模拟 ActiveRecord 模型的快捷方式，其名字颇为奇特，叫做 mock_model()。通常，你会在控制器或视图测试中使用它，以将控制器测试与模型实现细节隔离开来，使控制器测试完全独立于模型代码的正确性甚至代码本身。使用模拟模型可以让控制器测试运行得更快——无需访问数据库——并可能使其更加健壮。此外，它明确地将指定模型行为的责任放在 RSpec 模型文件中，这正是其应有之处。用法大致如下：

```ruby
mock_project = mock_model(Project, :name => "fred")
Project.stub(:find).and_return(mock_project)
```

mock_model() 的第一个参数可以是扩展 Rails 3 ActiveModel::Naming 模块的类，也可以是字符串。字符串参数必须求值为不存在的类，或者扩展 ActiveModel::Naming 的类。换句话说，你不能为非 ActiveRecord 类创建模拟模型。任何进一步的参数都是应被存根的模型方法的键/值对。¹⁰

使用 mock_model() 提供存根，使模拟对象表现得像一个一致的 ActiveRecord 模型。mock_model() 方法会生成一个 ID，并存根 new_record() 和 persisted() 以保持一致。可以通过向模拟对象传递 as_new_record() 来覆盖此行为，这会使其表现得像一条新记录，即没有 ID。

8. 从技术上讲，RSpec 将 list() 调用求值为 me.send(friends).send(first).send(name)，而不是 eval('me.friend.first.name')，以防两者之间存在实际差异。

9. 关于在 Rails 2 上安装 RSpec 的说明取决于具体版本，可在 http://wiki.github.com/dchelimsky/rspec-rails 上找到。

> ¹⁰. 和往常一样，在同一段落中同时使用“模型”和“模块”足以引起混淆——或者至少在大声朗读前需要做一些发声热身。

