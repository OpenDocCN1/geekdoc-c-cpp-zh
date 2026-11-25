

开始测试，之后我们可能会使用一些模型测试。我们需要一些状态报告数据来进行这个测试，而且我们尚未讨论过测试夹具。为了让这些测试能够运行，我们首先需要将一些示例数据放入测试中，然后使用这些数据来指定应用程序的行为。

## 测试视图

要测试视图，我们需要一些夹具数据。将以下内容添加到 test/fixtures/projects.yml 以创建一些项目：

```
Download huddle3/test/fixtures/projects.yml
huddle:
  name: Huddle Project
```

我们还需要一些状态报告，放在 test/fixtures/status_reports.yml 中。

```
Download huddle3/test/fixtures/status_reports.yml
one_tue:
  project: huddle
  user: one
  yesterday: Worked on Huddle UI
  today: Doing some testing
  status_date: 2009-01-06

one_wed:
  project: huddle
  user: one
  yesterday: Did Some Testing
  today: More Testing
  status_date: 2009-01-07
```

```
Download huddle3/test/fixtures/status_reports.yml
two_tue:
  project: huddle
  user: two
  yesterday: set up huddle schema
  today: pair programming with one
  status_date: 2009-01-06

two_wed:
  project: huddle
  user: two
  yesterday: sick
  today: trying to pair again
  status_date: 2009-01-07
```

我们可以使用这些夹具数据开始测试。show() 控制器方法应该收集该项目的报告并按日期分组。

将以下内容放入 test/functional/projects_controller_test.rb：

```ruby
Download huddle3/test/functional/projects_controller_test.rb
test "project timeline index should be sorted correctly" do
  set_current_projects(:huddle)
  get :show, :id => projects(:huddle).id
  expected_keys = assigns(:reports).keys.sort.map { |d| d.to_s(:db) }
  assert_equal(["2009-01-06", "2009-01-07"], expected_keys)
  assert_equal(
    [status_reports(:one_tue).id, status_reports(:two_tue).id,
     assigns(:reports)[Date.parse("2009-01-06")].map(&:id)])
end
```

在第 4-5 行，这断言了一个名为 @reports 的对象被创建，其键是找到的报告的日期。第 6-8 行断言每个键包含其报告，并按用户名排序（严格来说，是用户的电子邮件——我们尚未在用户模型中使用名称字段）。

当然，这个测试会失败，因为 assigns(reports) 是 nil。

转到控制器本身，我们将赋值操作推迟到模型中。在 app/controllers/projects_controller.rb 中：

```ruby
Download huddle3/app/controllers/projects_controller.rb
def show
  @project = Project.find(params[:id])
  @reports = @project.reports.grouped_by_day
  respond_to do |format|
    format.html # show.html.erb
    format.xml { render :xml => @project }
  end
end
```

这意味着我们现在需要在 test/unit/project_test.rb 中编写一个模型测试：

```ruby
Download huddle3/test/unit/project_test.rb
test "should be able to retrieve projects based on day" do
  actual = projects(:huddle).reports.grouped_by_day
  expected_keys = actual.keys.sort.map { |d| d.to_s(:db) }
  assert_equal(["2009-01-06", "2009-01-07"], expected_keys)
  assert_equal([
    status_reports(:one_tue).id, status_reports(:two_tue).id,
    actual[Date.parse("2009-01-06")].map(&:id)])
end
```

这直接复制了我们刚刚放入控制器测试中的代码，这引发了一个问题：我们是否需要同时编写控制器测试和模型测试。模型测试很重要，因为它更接近实际实现，也是编写错误情况测试的最简单地方。控制器测试仅增加了一条信息，即模型方法确实被控制器调用——严格来说，控制器测试不需要重新验证模型逻辑。如果需要，你可以从控制器测试中删除模型特定的断言。这是控制器中使用模拟对象调用的经典位置，这将防止控制器测试依赖于模型中的特定代码。模拟对象本身是一个庞大的主题，在第 7 章“使用模拟对象”（第 101 页）中有更详细的介绍。就目前而言，重复的测试不是问题。

- 3. 另一个选择是使用集成测试或 Cucumber 验收测试来替代控制器测试。
- 4. 像 Shoulda 这样的框架可以为关联提供简单的一行测试——在这种情况下，添加这一行可能是值得的。

无论如何，通过这个测试需要一些代码。在 app/models/project.rb 中：

```ruby
has_many :status_reports

def grouped_by_day
  status_reports.by_user_name.group_by(&:status_date)
end
```

此前，这个模型是空白的：我们在这里添加了 has_many 行，因为通过测试需要它。请注意，我们不需要单独测试 has_many 的作用——这本身就是 Rails 框架的一部分。当我们开始为该模型的功能编写测试时，关联行的需求立即显现出来。

实际方法使用了 Rails ActiveSupport 的 group_by()，它返回我们想要的哈希结构。by_user_name 将是 StatusReport 内部的一个命名作用域，用于根据用户的登录名对报告进行排序。在处理这个方法时，很明显这个命名作用域会足够复杂，需要有自己的测试。在 test/unit/status_report_test.rb 中：

```ruby
test "by user name should sort as expected" do
  reports = StatusReport.by_user_name
  expected = reports.map { |r| r.user.email }
  assert_equal ["one@one.com", "one@one.com",
                "two@two.com", "two@two.com"], expected
end
```

你之所以这样做，是因为命名作用域跨越了关联。对于简单的作用域，可能不值得费这个劲，因为该功能大部分由 Rails 覆盖，并且现有测试也很容易覆盖。基本上，如果你担心自己可能写不对作用域，才可能会编写这个测试。

这里有两个重叠的问题：何时测试框架提供的功能，以及何时测试仅由其他已测试方法调用的私有或从属方法。准则是：只有当应用程序的逻辑发生变化时，才需要编写新测试。例如，如果我们从一个已经过测试的较大方法中重构出一个较小的方法，我们就不需要针对较小的方法编写专门的测试——它只是对已测试逻辑的重构。如果从属方法后来增加了额外的逻辑，我们就需要为该方法编写测试。如果在较小的方法中发现了 bug，那么它应该立即拥有测试。

`app/models/status_report.rb` 中的作用域如下所示：

```ruby
Download huddle3/app/models/status_report.rb
scope :by_user_name, :include => "user",
  :order => "users.email ASC",
  :conditions => "user_id IS NOT NULL"
```

所有测试都通过了。

这是我第一次编写这段代码时实际遵循的顺序：控制器测试、Project 模型测试、Project 模型实现（检查后，一行代码直接写出）、作用域测试，然后是作用域代码（中间关于如何管理用户表有些犹豫不决）。这可能不完全符合测试优先的原则，但在整个过程中，我从未在测试/代码两侧的一边编写超过大约五行代码而不跳到另一边，也从未超过一两分钟不运行测试套件。

这就是 TDD 成功的关键。在代码和测试之间保持紧密的反馈循环：永远不要让其中一方领先太多。

- 5. 在 Rails 2.x 中，该代码将以 `named_scope` 而不是 `scope` 开头。在 Rails 3 中，这也可以写成普通的类查找方法，因为 Rails 3 的 ActiveRecord 组件可以像命名作用域一样组合。

现在我们需要一个真正的视图测试来验证进入视图层的内容是否合理。回到 test/functional/projects_controller_test.rb：

```ruby
Download huddle3/test/functional/projects_controller_test.rb

test "index should display project timeline" do
  set_current_project(:huddle)
  get :show, :id => projects(:huddle).id
  assert_select "div[id ^= day]", :count => 2
  assert_select "div#2009-01-06_day" do
    assert_select "div[id ^= report]", :count => 2
    assert_select "div#?", dom_id(status_reports(:one_tue))
    assert_select "div#?", dom_id(status_reports(:two_tue))
  end
  assert_select "div#2009-01-07_day" do
    assert_select "div[id ^= report]", :count => 2
    assert_select "div#?", dom_id(status_reports(:one_wed))
    assert_select "div#?", dom_id(status_reports(:two_wed))
  end
end
```

继续着眼于视图层的语义级测试的思路，这个测试检查每个日期是否有一个 div 标签，并且该标签内部是否为每个状态报告有一个 div 标签。即使加入 div 可能也过于具体——这些可能是表格行或其他内容。计数测试是为了防止出现比预期更多的内容，而仅测试已知标签的存在无法捕捉到这一点。在此例中，我们还在测试是否正好有两天的报告，并且每天有两个报告。这是为了与我们刚刚设置的夹具数据相匹配，并快速展示夹具的一个弱点——对夹具数据的更改可能会破坏此测试。

此外，为了使其工作，请在 test/test_helper.rb 的类定义中添加这一行：

```ruby
Download huddle3/test/test_helper.rb

include ActionController::RecordIdentifier
```

这使我们可以在测试中使用 dom_id() 方法，这很方便。

- 6. 在 Rails 2.x 中，使用 `include ActionView::Helpers::RecordIdentificationHelper` 这一行来包含模块。

