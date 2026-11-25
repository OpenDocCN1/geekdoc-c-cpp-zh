

- 允许调用任意次数，已调用一次：
  `Project(id: integer, name: string, created_at: datetime, updated_at: datetime, start_date: date, end_date: date).find(2)`

- 允许调用任意次数，已调用一次：
  `Project(id: integer, name: string, created_at: datetime, updated_at: datetime, start_date: date, end_date: date).find(1)`

在我们进一步讨论模拟对象之后，这条消息的核心内容或许会更清晰一些，但要点很简单：我们做了一些Mocha没料到的事情。而Mocha不喜欢意外。

`with()` 描述符可以附加到返回值或抛出的异常上：

```ruby
Project.stubs(:find).with(1).returns(
  Project.new(:name => "Project Greenlight"))
Project.stubs(:find).with(nil).raises(Exception)
assert_equal("Project Greenlight", Project.find(1).name)
assert_raises(Exception) { Project.find(nil).name }
```

`with()` 声明可以以多种方式变得更加复杂——坦白说，其中一些的实际应用让我摸不着头脑，但我们会快速过一遍。

最一般地，我们可以将一个块传递给 `with`，而不是传递参数：

```ruby
proj = Project.new
proj.stubs(:status).with { |value| value % 2 == 0 }.returns("Active")
proj.stubs(:status).with { |value| value % 3 == 0 }.returns("Asleep")
```

当被存根的方法被调用时，如果 `with()` 块返回 true，则该期望被视为匹配：

```
>> proj.status(2)
=> "Active"
```

如果多个块返回 true，则似乎最后声明的一个获胜：

```
>> proj.status(3)
=> "Asleep"
>> proj.status(6)
=> "Asleep"
```

如果没有任何块返回 true，我们就会得到一个意外调用错误，就像刚才一样。

Mocha 还定义了一组参数匹配器，以提供更灵活的 `with()` 行为。以下是似乎最有用的那些匹配器的不完整列表。请注意，所有这些行为都可以使用块语法来实现。

instance_of() 匹配器及其相关表亲 is_of() 匹配任何给定类的传入参数。使用 instance_of() 如下：

```ruby
proj = Project.new()
proj.stubs(:tasks_before).with(instance_of(Date)).returns(3)
proj.stubs(:tasks_before).with(instance_of(String)).raises(Exception)
```

这或任何其他 Mocha 匹配器都可以使用 Not() 方法进行否定。（是的，它是大写的，据推测是为了避免与关键字 not 发生奇怪的解析冲突。）

```ruby
proj = Project.new()
proj.stubs(:tasks_before).with(Not(instance_of(Date))).returns(3)
```

我们可以使用 any_of() 匹配器将存根应用于多个可能的参数：

```ruby
proj.stubs(:thing).with(any_of('a', 'b')).returns('abababa')
```

这将匹配以下任意一个：

```ruby
proj.thing('a')
proj.thing('b')
```

我们还可以将 any_of() 与其他匹配器嵌套使用，不过很快就会陷入一堆语法中：

```ruby
proj.stubs(:thing).with(any_of(instance_of(String),
  instance_of(Integer))).returns("Argh")
```

另一个有用的匹配器是 regexp_matches()，它允许我们匹配——猜猜什么？——正则表达式：

```ruby
proj.stubs(:thing).with(regexp_matches(/^user/)).returns("A User!")
```

可以使用 has_entry() 匹配器将哈希参数与特定键/值对的存在进行匹配：

```ruby
proj.stubs(:options).with(has_entry(:verbose => true))
```

此片段中的存根将匹配任何包含 :verbose => true 条目的哈希参数，无论哈希的其他内容是什么。

还有大约十几个这样的匹配器，很多，嗯，可以说在实际应用中价值有限。与其让你的脑袋装满一堆永远用不到的东西，不如我邀请你查阅 Mocha 文档 http://mocha.rubyforge.org 以获取完整列表。

`with()` 的一个可能用途是帮助绕过前一节中提到的 ActiveRecord 对象问题。Anthony Caliendo 提出了以下巧妙解决方案，用于在测试中为 ActiveRecord 对象创建模拟或存根，并使其仍然应用于控制器创建的 ActiveRecord 对象。⁴

请记住，问题在于控制器的数据库调用创建了一个与你附加存根的对象完全不同的 Ruby 对象。但你可以深入 ActiveRecord 内部，在测试辅助方法中定义以下内容：

```ruby
def mock_active_records(records)
  records.each do |record|
    record.class.stubs(:instantiate).with(
      has_entry('id' => record.id.to_s)).returns(record)
    record.stubs(:reload).returns(record)
  end
end
```

这里的关键短语是第 3 行中的 `stubs(:instantiate).with`。该方法使用一组用于创建 ActiveRecord 对象的键/值对进行调用。然后在第 4 行，Mocha 的 `has_entry` 装饰器用于声明：如果键/值对集合包含与已知记录 ID 匹配的 `id` 条目，则直接返回该对象。`instantiate()` 方法从 `ActiveRecord::Base.find()` 调用，因此任何尝试从数据库检索该对象的机制都会在此被捕获，这样如果你请求的对象 ID 与已知对象之一匹配，该对象将被直接返回，而无需再次访问数据库。`reload()` 方法也以类似方式存根。

示例用法可能如下所示：

```ruby
test "My projects might be properly saved" do
  @bluebook = Project.make(:name => "Project Bluebook")
  @runway = Project.make(:name => "Project Runway")
  mock_active_records(@bluebook, @runway)
  @bluebook.stubs(:save => true)
  @runway.stubs(:save => false)
end
```

请注意，你必须使用 `mock_active_records()` 方法标记你将要使用的记录，并且实际上还要在这些对象上指定任何其他存根或模拟。这里有几点需要注意，最明显的是，你可能会发现的所有 ActiveRecord

4. 此方法在 http://www.pathf.com/blogs/2009/08/using-mocha-for-activerecord-partial-mock... 中有更详细的描述

在你的测试中都需要包含在 mock_active_records() 调用中，因为尝试使用不匹配的哈希调用存根的 instantiate() 方法会触发期望错误。在一个只有几个对象定义的工厂宇宙中，这可能不是一个难以接受的约束。此外，ActiveRecord 的内部机制未来可能会发生变化，导致此机制停止工作。

如果你只需要模拟一两个对象并且被测试的方法很简单，还有一个更简单的选择。

```ruby
test "My projects might be properly saved" do
  @bluebook = Project.make(:name => "Project Bluebook")
  Project.stub(:find).returns(@bluebook)
  @bluebook.stubs(:save => true)
  post :update, :id => @bluebook.id
end
```

一切所做的就是存根 Project 类，使其在调用 find() 时始终返回 @bluebook。这确保了使用 find() 查找对象的控制器方法返回与你在测试中设置的相同对象。这里有明显的限制——基本上，我们假设测试只需要创建一个 Project 对象。但有很多情况，比如简单的更新或创建方法，该假设成立，这是在测试与被测试方法之间共享存根对象的一种相当干净的方式。

## 7.4 模拟，模拟，模拟

真正的模拟对象保留了存根的基本理念——在不实际调用活方法的情况下返回指定值——并增加了一个要求：指定的方法必须在测试期间实际被调用。换句话说，模拟就像是一个带有态度的存根，它期望——不，是要求——其参数在测试中匹配，否则我们就会得到测试失败。

与存根一样，Mocha 提供了一种从零创建模拟对象的方法，以及向现有对象添加模拟期望的方法。用于裸模拟创建的方法是 mock()：

```ruby
test "a sample mock" do
  mocky = mock(:name => "Paul", :weight => 100)
  assert_equal("Paul", mocky.name)
end
```

碰巧的是，这个测试失败了：

