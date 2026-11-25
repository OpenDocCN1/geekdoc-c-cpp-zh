

RSpec，第 186 页）。使用这些工具编写时，每个测试一个断言的版本比全包式测试版本更易读。

这里存在权衡：将所有断言放在同一测试方法中，可以获得清晰度和内聚性的好处，但会阻止测试独立运行。在全包式测试中，如果 assert story.completed? 失败，你甚至无法进行 assert story.blocked? 的检查。如果所有断言都在单独的测试中，一切都会独立运行，但更难确定测试之间的关系。（多测试版本运行也更慢。）

也就是说，当你编写覆盖方法不同分支或错误测试的单独测试时，它们应该是不同的测试方法（除非方法设置极其简单）：

```
test "full names" do
  ui = User.create(:first_name => "Fred", :last_name => "Flintstone")
  assert_equal("Fred Flintstone", user.full_name)
end
```

```
test "full names with a middle initial" do
  ui = User.create(:first_name => "Fred", :last_name => "Flintstone", :middle_initial => "D")
  assert_equal("Fred D. Flintstone", user.full_name)
end
```

```
test "full name where there's no first name" do
  ui = User.create(:last_name => "Flintstone")
  assert_equal("Flintstone", user.full_name)
end
```

在这种情况下，你确实希望每个测试独立运行：试图将所有分支都塞进一个测试中，未来会非常难以阅读。

## 5.4 断言差异，或不

Rails 添加到基本单元测试的两个断言是常见测试模式的强大替代方案。以下测试断言，在 create() 调用后，用户数比之前多一个：

```
test "creating creates a user" do
  pre = User.count
  User.create(:first_name => "Noel")
  post = User.count
  assert_equal(pre + 1, post)
end
```

使用 assert_difference()，测试可以编写而无需重复调用 User.count()：

```
test "creating creates a user" do
  assert_difference 'User.count' do
    User.create(:first_name => "Noel")
  end
end
```

assert_difference() 的第一个参数是一段 Ruby 代码字符串。该字符串的值使用 eval() 计算。块内的代码被执行，字符串的值被重新计算。默认情况下，期望新值比旧值多一，但你可以通过传入第二个参数来调整此行为，例如 assert_difference('User.count', 0) 用于断言无变化，或 assert_difference('User.count', -1) 用于断言删除一个用户。

如果你想检查多个代码片段，有两种选择。assert_difference() 的调用可以嵌套：

```
test "create a user and a log entry" do
  assert_difference 'User.count' do
    assert_difference 'LogEntry.count' do
      User.create(:first_name => "Noel")
    end
  end
end
```

或者，如果所有片段的差异数相同，可以将片段作为列表传入：

```
test "creating creates a user" do
  assert_difference ['User.count', 'LogEntry.count'] do
    User.create(:first_name => "Noel")
  end
end
```

最后，assert_no_difference('User.count') 是 assert_difference('User.count', 0) 的语法糖。

## 5.5 测试 Active Record 查找器

在 Rails 3 中，你可以将单独的数据库逻辑片段编写为独立方法，并任意组合它们。例如，如果你经常需要，比如说，按电子邮件地址排序的用户、所有活跃用户列表，或者仅从数据库查找调用中获取五个用户，你可以将所有这些编写为独立的查找器方法：5

5. 在 Rails 2 中，你会将这些编写为 named_scopes，这允许以相同方式组合它们。你可以在 Rails 3 中使用 scopes，但所有 ActiveModel 查询的可组合性使得这不那么必要。

```
def self.by_email
  order("email ASC")
end
```

```
def self.active_only
  where(:active => true)
end
```

```
def self.limit_to(x)
  limit(x)
end
```

这些方法随后可以像任何其他 ActiveRecord find() 命令一样使用。

```
User.by_email
User.active_only
User.limit_to(5)
```

但最棒的是，这些方法可以组合，这为你提供了一种非常易读的方式来表达复杂的数据库查询：

```
User.active_only.by_email.limit_to(5)
```

因此，能够组合此逻辑非常棒。但这些方法处于你可能编写的方法与 Rails 核心功能之间的尴尬位置，引发了如何最好地测试你放在 named scope 声明中的功能的问题。以下是一些指导原则。

类查找器通常在重构步骤中提取。在这种情况下，你可能不需要新测试来覆盖该 scope——就像重构中提取的任何其他方法一样，它不是逻辑变更，因此对于 TDD 目的来说，原始测试已经覆盖了它。即便如此，如果查找器方法最终位于与原始方法不同的类中，将处理 scope 的测试逻辑转移到新类中的测试通常很有用。

在测试任何数据库查找行为时，你想要避免的陷阱是测试对数据库的 SQL 调用的性质，而不是测试调用的结果。换句话说，提取 named scope 对象将用于联系数据库的参数并不太难。但是，仅测试你的方法最终以 {:active => true} 作为其查找参数实际上对你没有任何帮助。仅测试参数对数据库行为毫无说明，而你通常想要验证的是实际行为。

以下方法可能会有帮助；它可用于测试任何从数据库提取一组记录的方法（这意味着它对仅影响，比如说，输出排序顺序的方法没有帮助）。此方法使用 Shoulda 语法，将待测查找器方法作为符号、传递给方法的任何参数，然后是一个块：

```ruby
def self.should_match_find_method(named_scope, *args, &block)
  should "match a find method #{named_scope}" do
    ar_class = self.class.model_class
    found_objects = ar_class.send(named_scope, *args)
    assert !found_objects.blank?
    found_objects.each do |obj|
      assert block.call(obj)
    end

    unfound_objects = ar_class.all - found_objects
    assert !unfound_objects.blank?
    unfound_objects.each do |obj|
      assert !block.call(obj)
    end
  end
end
```

这段代码做三件事。首先，在第 3 行和第 4 行，它提取正在测试的模型类，并在该模型类上调用查找方法，从而得到一组该方法的实例。然后在第 5–8 行，匹配对象列表中的每个实例都要针对块进行测试，并且必须返回 true 才能使测试通过。同样重要的是，第 11–14 行将块针对方法未返回的所有实例运行，并断言块对每个实例都返回 false。

此测试的示例用法可能如下——请注意，该测试是一个类级方法，并假设用户群已在 setup 中创建：

```ruby
setup :create_users

def create_users
  active_user = User.create(:active => true)
  inactive_user = User.create(:inactive => true)
end

should_match_find_method :active_only { :active == true }
```

此测试验证 named scope 是否正确地将所有用户分为活跃和非活跃组。你不需要为这个测试创建几十个用户对象——你只需要每个类别至少有一个。创建额外对象只会减慢测试速度。这种测试风格的一个好特性是，测试对新对象的创建具有相对强的鲁棒性。例如，如果你在测试中还有 fixture 数据，fixture 中创建的任何新用户都会被简单地分到正确的组并进行验证。测试将继续通过。

## 5.6 接下来的内容

Rails 单元测试并不是测试数据的唯一重要部分。在本部分的剩余章节中，我们将比较 fixture 数据与 factory 数据，并了解何时使用其中一种。我们将展示如何使用模拟对象来测试应用程序中原本可能难以触及的部分。并且，我们将介绍一些棘手的数据类型，例如日期和时间，这些数据尚未完全覆盖测试。

