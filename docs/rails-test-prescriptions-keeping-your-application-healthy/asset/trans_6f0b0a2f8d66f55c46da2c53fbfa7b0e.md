

你可以使用 stub() 方法对任何对象的任何方法进行存根。此策略适用于普通对象和类。在 stub() 之后使用 and_return() 来设置存根方法返回的值。作为快捷方式，你可以在调用 stub() 时将方法和返回值作为键/值对指定。你还可以将 stub() 与 and_raise() 链式调用，从而模拟抛出异常：

```
user.stub(:friend_count).and_return(12)
user.stub(:friend_count => 12)
User.stub(:total_friend_count).and_return(345)
User.stub(:find).and_raise(ActiveRecord::RecordNotFoundException)
```

如果你希望存根方法的返回值是动态的，请将块传递给 stub()，该块将以传递给该方法的任何参数调用：

```
user.stub(:find) do |arg|
  if arg == 1 User.me else User.you end
end
```

and_return() 方法可以接受多个参数，在这种情况下，RSpec 在后续对存根方法的调用中一次返回一个参数。如果进行更多调用，它不会循环回第一个参数，而是反复返回最后一个值。你也可以将块传递给 and_return()，方式与将块传递给 stub() 相同。

你可以使用 should_receive() 方法在任何对象的任何方法上设置模拟期望。如第 7 章“使用模拟对象”（第 101 页）中更详细地讨论的那样，模拟与存根的区别在于，它设置了特定方法将被调用的期望，如果该期望未满足，则测试失败：

```
user.should_receive(:friend_count).and_return(12)
user.should_not_receive(:friend_count)
```

与 Mocha 类似，你可以使用 with() 方法根据调用参数过滤模拟。这些参数对 stub() 和 should_receive() 都有效：

```
user.should_receive(:is_a_friend?).with(:noel).and_return(true)
```

有几个匹配器可以用作 with() 的参数替代。它们的范围与 Mocha 版本相似，因此我不会在此深入介绍。请查看 RSpec 关于期望的文档：http://rspec.info/documentation/mocks/message_expectations.html。

RSpec 的默认期望是模拟方法将被调用恰好一次，你可以通过在模拟方法链中包含 once() 方法来使此期望显式化。同样，与 Mocha 类似，twice()、at_least()、at_most() 和 exactly(x).times() 等其他方法可以更改默认行为：

```
user.should_receive(:friend_count).exactly(3).times.and_return(7)
```

## 让主体即主体

RSpec 有多种方法可以使测试更简洁，同时保持清晰。测试设置中一个常见的问题是，before() 块会变得杂乱，充满许多不同的、不相关的设置项。在 Test::Unit 中，你可以有多个 setup 方法来清理事物。在 RSpec 中，你有 let() 方法：

```
describe "user behavior" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  it "should let users be friends" do
    me.add_friend(you)
    you.should have(1).friend
  end
end
```

使用 let()，你可以在当前示例组中提供一个变量，而无需将其放在 before() 块中。每个 let() 方法都接受一个符号参数和一个块。然后可以将符号作为局部变量来调用：第一次调用符号会调用块并缓存结果；后续调用返回相同的结果，而不会重新调用块。在前面的示例中，在第 6 行调用 me 会触发第 2 行上的 let() 块，返回一个名为 "Noel" 的用户对象，随后可以在示例中使用它。you 对象的行为类似，但请注意，you 块是由第 6 行对 you 的引用触发的；当在下一行引用 you 时，将使用缓存的对象。

本质上，let() 调用是定义方法并记忆结果的语法糖，如下所示：

```
def me
  @me ||= mock_model(User, :name => "Noel")
end
```

这里的主要陷阱是，除非调用 let 块，否则它不会执行。这通常是件好事，因为你的测试不会花时间创建未使用的对象。有时，如果你期望对象已经存在，可能会遇到麻烦。对于一个人为构造的问题案例，请注意，此示例将失败，因为两个 let() 块从未被调用：

```
describe "user behavior" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  specify { User.count.should == 2 }
end
```

你可以通过使用 let!() 方法而不是 let() 来确保调用块。

我经常使用 let() 来清理示例设置并减少创建实例变量的需求。不过，当我真的想让 RSpec 代码更简洁时，我会使用 RSpec 的 subject 功能。RSpec 使用 subject 来减少一系列针对同一被测对象的测试中的重复。不过，公平地说，确实有 Ruby 开发者认为 subject 相关内容太过“神奇”，以牺牲清晰度为代价来换取简洁。7

假设我们有一系列如下所示的测试：

```
describe "a lot of tests" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  before(:each) do
    me.add_friend(you)
  end

  specify { me.should have(1).friend }
  specify { me.should be_valid }
  specify { me.should be_friends_with(you) }
  specify { me.should_not be_friendless }
end
```

这四个断言中存在重复，即它们都以 me 开头。在这种情况下，这更多是一种小烦恼，而不是严重的可读性差距。然而，你很容易会看到一系列需要检查类似 me.friends.first.dresses.first 的测试，反复输入这一点有点烦人。

7. 顺便说一句，我喜欢使用 subject，尤其是因为它们与单一断言风格配合得很好。

在 RSpec 中，你可以使用 subject() 方法为示例组中的所有规范指定一个共同的接收者。subject() 接受一个块，并且像 let 一样，在块第一次被调用后缓存结果。在封闭的示例组中，任何没有接收者的 should() 调用都将使用定义的 subject 作为接收者。因此，示例可以重写如下：

```
describe "a lot of tests" do
  let(:me) { User.new(:name => "Noel") }
  let(:you) { User.new(:name => "Erin") }

  before(:each) do
    me.add_friend(you)
  end

  subject { me }

  it { should have(1).friend }
  it { should be_valid }
  it { should be_friends_with(you) }
  it { should_not be_friendless }
end
```

第 8 行中的 subject() 声明意味着，接下来四行中所有看似裸露的 should 调用都指向 subject。这是否能提高测试的可读性是主观的——我认为可以，只要规范简短且与 subject 声明距离合理。虽然这个特定测试中的 subject 相当简单，但块可以是任意复杂的。（另外，请注意，我已从 specify() 切换到 it()，仅仅是因为大声读出该行时，一个读起来比另一个更好。）

使用 subject 的一个明显限制是，你必须针对 subject 本身指定匹配器，而不是针对 subject 的任何属性或子方法。例如，在前面的代码中，我们可以指定 subject 应该 be_valid，但不能说任何关于 subject 的 name 的事情。这一限制可能会严重限制 RSpec subject 的实用性，因此不奇怪的是，实际上有一种方法可以做到这一点：

```
subject { me }
its(:name) { should == "Noel" }
its("friends.first.name") { should == "Erin" }
```

its() 方法接受一个符号或字符串作为参数，以及一个块。如果参数是符号，则在 subject 上调用同名方法，并将结果值用作

