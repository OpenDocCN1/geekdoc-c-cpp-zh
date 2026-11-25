

第 3 行在这里起着关键作用，将返回值绑定到方法 :name。从技术上讲，stubs() 返回一个 Mocha Expectation 对象，它实际上是真实对象的代理。returns() 方法是该 Expectation 对象的一个方法，用于将返回值与方法关联。

由于 Ruby 中的类本身也就是对象，你可能会期望可以像 stub 实例对象一样 stub 类。你是对的：

```
Download huddle/mocha/test/unit/project_test.rb

Line 1 test "let's stub a class" do
2   Project.stubs(:find).returns(Project.new(:name => "Project Greenlight"))
3   project = Project.find(1)
4   assert_equal("Project Greenlight", project.name)
5   end
```

在这个测试中，类 Project 被 stub 为每当调用 find() 时都返回特定的项目实例。在第 3 行，当调用 Project.find() 时，find() 方法通过 stub 返回该对象。

现在我们可能有进展了……你会注意到，这个测试使用了 find() 方法的结果，而没有实际访问数据库。不难发现，有些 Rails 程序员认为在测试环境中使用数据库成本过高，而这是一种（诚然，过于简化的）避免使用数据库的策略。再次提醒，这个 stub 不应该用于验证 find() 方法是否工作；它应该被其他需要在测试过程中使用 find() 方法来到达实际被测试的其他逻辑的测试所使用。

returns() 有一些高级用法，偶尔可能会很有趣。如果指定了多个返回值，stub 的方法会一次返回一个，如下面的 irb 会话所示：

```
>> stubby = Project.new
=> #<Project id: nil ... >
>> stubby.stubs(:user_count).returns(1, 2)
=> #<Mocha::Expectation:0x221e470... , side_effects[]>
>> stubby.user_count
=> 1
>> stubby.user_count
=> 2
>> stubby.user_count
=> 2
```

stub 的方法会遍历传递给 returns() 的值。请注意，这些值不会循环；最后一个值会重复多次。

你可以使用 then() 方法获得同样的效果，并加上一些语法糖——你可以随意链接任意多个这样的调用：

```
stubby.stubs(:user_count).returns(1).then.returns(2)
```

stub 对象的一个非常常见的用途是模拟异常情况。如果你希望 stub 的方法抛出异常，可以使用 raises() 方法，它接受一个异常类和一个可选的消息：

```
stubby.stubs(:user_count).raises(Exception, "oops")
```

你甚至可以链式调用 returns() 和 raises()：

```
stubby.stubs(:user_count).returns(1).then.raises(Exception)
```

另一个常见的用例是，如果你希望测试期间创建的类的所有实例都对同一个 stub 做出响应。这是通过类方法 any_instance() 来管理的，后面跟上你想要添加的任何 returns() 或 raises() 期望。例如：

```
Project.any_instance.stubs(:save).returns(false)
```

使用这个小技巧，你可以纠正标准 Rails 脚手架中一个令人烦恼的问题。就目前的构成而言（至少，就撰写本文时而言），Rails 为标准 script/generate scaffold 控制器生成的测试并未覆盖 100% 的控制器方法。具体来说，create() 和 update() 的失败条件未被覆盖。我一直认为，没有真正的理由，这个疏忽是因为使用 mock 包测试这些是最简单的方法，而 Rails 团队不想强制规定某个特定的包。

- 2. 出于某种原因，Mocha RDoc 说 returns(1,2) 与 returns(1,2) 相同——根据我的测试，这不正确。returns(1, 2) 返回数组 [1, 2]，而 returns(1, 2) 在连续调用中先返回 1，再返回 2。
- 3. 另一种可能性：他们只是觉得这太微不足道，不值得关心。

这是针对 Huddle Project 类的——你需要对自己的类做一些小调整：

```ruby
test "fail create gracefully" do
  assert_no_difference('Project.count') do
    Project.any_instance.stubs(:save).returns(false)
    post :create, :project => { :name => 'Project Runway' }
    assert_template('new')
  end
end

test "fail update gracefully" do
  Project.any_instance.stubs(:update_attributes).returns(false)
  put :update, :id => projects(:huddle).id, :project => { :name => 'fred' }
  assert_template('edit')
  actual = Project.find(projects(:huddle).id)
  assert_not_equal('fred', actual.name)
end
```

这两个测试具有相同的基本格式。每个测试中的第一个命令设置一个 any_instance() 期望（第 3 行和第 10 行）；然后运行实际的控制器命令（第 4 行和第 11 行）。之后是验证：首先使用错误相关的模板（第 5 行和第 12 行），然后验证实际的创建或更新未发生。对于 create，这是 assert_no_difference() 调用，验证 Project.count 不会改变；对于 update，则是验证更新表单中的 :name => 'fred' 实际上不会被发送到数据库。

你们中目光敏锐的人可能已经意识到，虽然这个测试的 create() 版本需要使用 any_instance()，因为在运行时不知道正在创建的确切实例，但 update() 版本实际上可以在 project(:huddle).id 上加一个 stub，因为这是唯一考虑的实例，且其身份在控制器调用之前就已知。说得有道理。不过，在实践中，控制器中的 find() 方法并不保证返回与测试中使用的完全相同的对象——它很可能会创建一个新实例，该实例是 fixture 数据的副本，但从数据库加载。如果是这样，仅限于测试中创建的特定实例的 stub 不会应用于控制器中创建的实例。在下一节介绍 with() 后，我们将看到一个针对此问题的潜在 hack/变通方法。

使用 any_instance() 时需要注意的一个相关陷阱是，通过 any_instance() 声明的 stub 或 mock 仅适用于声明之后创建的实例。具体来说，Rails fixture 对象（通过 users(:fred) 等特殊 fixture 方法访问，在测试开始时已生成）不会响应 stub 或 mock——对象需要从数据库重新创建，double 才能应用。

此外，第 13 行中的 find() 方法调用是必需的，以强制检查数据库，查看数据库记录是否已更改——你可以通过在 projects(huddle) 上调用 reload() 来获得相同的效果。否则，对数据库所做的更改不会反映在已创建并在内存中的实例上。最后，也许最明显的是，当你将此调整为自己的类时，第 11 行调用中的表单部分需要包含实际属于所考虑类的属性。

## 7.3 带参数的 Stubs

调优 stub 的下一个层次是根据输入参数返回不同的值。在 Mocha 中，这是通过 with() 方法来管理的：

```ruby
Download huddle_mocha/test/unit/project_test.rb
test "let's stub a class again" do
  Project.stubs(:find).with(1).returns(
    Project.new(:name => "Project Greenlight")
  )
  Project.stubs(:find).with(2).returns(
    Project.new(:name => "Project Blue Book")
  )
  assert_equal("Project Greenlight", Project.find(1).name)
  assert_equal("Project Blue Book", Project.find(2).name)
end
```

如前例所示，在最简单的形式中，with() 方法接受一个或多个参数。当调用 stub() 方法时，Mocha 会在传递的参数和声明的 stubs 之间查找匹配项，并返回与这些参数匹配的值。

需要注意的一点是，通过将期望与特定输入值绑定，你将 Mocha stub 限制为仅那些输入值。换句话说，如果我们在这个测试中尝试 Project.find(3)，测试将失败——这对于 stub 来说是一个反直觉的结果。失败会触发下面这个相当晦涩的错误消息：

```
test/let's_stub_a_class_again(ProjectTest)
[/test/unit/project_test.rb:43]:
unexpected invocation: Project(id: integer, name: string,
created_at: datetime, updated_at: datetime, start_date: date,
end_date: date).find(3)
satisfied expectations:

