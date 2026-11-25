

在上下文中，我们通过调用方法 `setup()` 和 `teardown()` 来定义设置和拆卸块。我们可以拥有任意数量的不同设置或拆卸块；它们将按定义顺序执行。示例如下：

```
class ProjectControllerTest < ActionController::TestCase
```

```
context "with an admin user" do
  setup do
    login_as_admin
  end

  teardown do
    logout
  end

  test "admin features" do
    # something administrative
  end
end
```

```
context "with a regular user" do
  setup do
    login_as_normal
  end

  test "normal features" do
    # something normal
  end
end
```

每个上下文中的测试都会在每个测试之前运行该上下文的 `setup()` 方法。我们仍然可以在任何上下文之外使用标准的 Test::Unit 设置和拆卸块。这些方法会在每个测试开始时，先于上下文设置方法被调用。

由于一个简单的 Ruby 方法即可创建上下文，我们可以像动态生成测试一样动态生成上下文：

```
["admin", "root"].each do |role|
  context "with a #{role} user" do
    setup do
      @user = User.new(:role => role)
    end

    test "can login" do
      # this test is run twice, once in each context
    end
  end
end
```

我并非一概推荐这样做，但这是可行的。在测试中使用这种元编程时需要小心，因为增加的复杂性会让错误更容易进入测试，而且元编程会让未来的读者更难理解测试。

上下文也可以嵌套，只需在旧上下文中声明一个新上下文即可实现。当我们有一个希望其他扩展该设置的测试共享的设置时，通常会这样做。在这个示例中，两个内部上下文共享 @product 对象，但一个测试管理员用户会看到什么，另一个测试普通用户会看到什么：

```
context "For the product show page" do
  setup { @product = Product.create(:name => "WonderFlonium") }

  context "with an administrative user" do
    setup { User.create(:admin => true) }
    should "see edit link" do
      get :show, :id => @product.id.to_s
      assert_select "a", "edit"
    end
  end

  context "with a normal user" do
    setup { User.create(:admin => false) }
    should "not see an edit link" do
      get :show, :id => @product.id.to_s
      assert_select "a", "edit", :count => 0
    end
  end
end
```

设置块的调用顺序符合预期，即从父上下文向下到子上下文——上下文可以嵌套任意深。不过，很难想象实际场景中需要超过三层（也许四层）的嵌套。无论如何，如果存在拆卸块，它们会按相反顺序解析，即从子上下文向上到父上下文。

嵌套上下文很棒，因为它们可以减少测试中的重复，特别是测试设置中的重复，这使得更容易将注意力集中在实际进行测试的部分。但是，如果上下文或其中的测试变得很长，就很容易难以跟踪通过各层嵌套上下文的执行线程。有时，为了让情况更清晰，在测试中保留少量重复是值得的。

## 11.2 Shoulda 基础

让我们简要讨论一下 Shoulda 的基础知识。它作为 gem 分发，因此对于 Rails 3，我们只需要将其包含在 Bundler 的 Gemfile 中：

```
gem "shoulda"
```

在 Rails 2.x 中，我们需要在 `config.rb` 文件中添加以下行：

```
config.gem 'shoulda', :lib => 'shoulda'
```

安装后，它会将自身插入 Test::Unit，因此使用 Shoulda 不需要进一步的 include 或 require。除了与 Test::Unit 配合使用外，Shoulda 的匹配器和断言功能也可以与 RSpec 集成。要实现这一点，需要在 `spec/spec_helper.rb` 文件的 RSpec 配置块之前某处添加 `require 'shoulda'`。

我们已经看到了使用 Shoulda 语法定义上下文的方法。在 Test::Unit 中，Shoulda 提供了 `should()` 方法来定义测试，这类似于 Rails 标准的 `test()` 方法或旧式的 `Test::Unit construct def test_`。在 Rails 添加 `test()` 方法（其作用基本相同）之前，这要酷得多。该方法接受一个字符串测试名称和一个定义测试的块。下面是一个简单示例：

```
should "actually work" do
  @user = User.new
  assert User.valid?
end
```

这将创建一个名为 `test_should_actually_work()` 的方法，并将其纳入标准的 Test::Unit 测试运行器中。

在上下文体中，我们可以定义任意数量的 `should()` 测试。为了澄清，`should()` 测试不需要位于上下文中；上下文只是一种将相关测试分组在一起的方便方式。

## 11.3 单断言测试

当添加到 Test::Unit 时，Shoulda 与 RSpec 有很多功能上的相似之处。然而，Shoulda 推广了一种不同的测试结构风格，该风格依赖于上下文和嵌套上下文。这种风格的定义特征是每个测试应仅包含一个断言的理念。本质上，原本会是带有一些设置和一系列断言的测试，现在将设置放在上下文设置中，而每个断言都成为一个独立的测试。

换句话说，测试包含三个基本步骤：设置测试数据、执行某个操作和验证结果。在传统风格的 Test::Unit 测试中，设置在设置块中，操作和验证在实际测试中。通常，一个测试有多个断言。

在单断言风格的测试中，设置和操作位于上下文设置中，实际测试中只留下验证。如下一节所示，Shoulda 带有许多宏，旨在在上下文体中使用，其中已执行被测操作。设计目标是每个测试仅包含一个断言，但显然这并不总是可行的。关于索引页面的一组示例测试可能如下所示：

```
context "with the index page" do
  setup do
    @p1 = Product.create(:name => "product 1")
    @p2 = Product.create(:name => "product 2")
    get :index
  end

  should "be successful" { assert_response :success }
  should "set the users" do
    assert_same_elements([@p1, @p2], assigns(:users))
  end
  should "display the table rows" do
    assert_select "tr.product_row", :count => 2
  end
end
```

此测试的操作 `get :index` 位于第 6 行的上下文设置中。每个 `should()` 测试都有一个断言，因此上下文实际上相当于更经典测试风格中的一个测试。在下一节的 11.4 节 Shoulda 断言中，我们将看到 Shoulda 有一些宏来简化编写这些测试，并在第 183 页的 11.7 节单行测试工具中，我们将看到一些用于单行测试的其他工具。

这种风格有一个显著优势：每个单独的断言现在都会独立运行。如果它们都在同一个测试中，一个断言的失败将阻止后续断言被求值。这使我们从测试套件中对代码有了稍微准确一些的看法。这种风格的主要缺点是速度损失，因为设置块现在为每个断言调用一次。如果设置向数据库添加了大量对象，可能会出现显著的减速。就可读性而言，我个人认为两种风格之间没有巨大差异，尽管单断言测试在简单情况下可能更清晰。但是，单断言风格确实往往会导致更深层嵌套的上下文，这些上下文可能难以浏览。

## 11.4 Shoulda 断言

除了 context() 和 should() 辅助方法外，Shoulda 还定义了一组额外的测试方法，可以使测试更易于阅读。

首先是几个可以描述为本应在 Rails 核心中的断言的方法。特别有用的两个是 assert_same_elements() 和 assert_contains()。assert_same_elements() 方法接受两个数组，如果数组包含相同的元素（即使元素顺序不同），则返回 true。因此，以下测试将通过：

```
should "have the same elements" do
  assert_same_elements([1, 1, 3, 4], [4, 1, 3, 1])
end
```

如果一个数组多次包含某个元素，则另一个数组必须包含相同次数的该元素。

同样有用的是 assert_contains()，它接受一个数组和一个对象。如果数组包含该对象，则断言通过。如果该对象恰好是正则表达式，则如果数组中的任何元素匹配该正则表达式，断言通过。其对应的是 assert_does_not_contain()：

```
should "contain things" do
  assert_contains([1, 2, 3, 4], 2)
  assert_does_not_contain([1, 2, 4], 7)
end
```

对于 ActiveRecord，我们有 assert_valid() 和 assert_save()，两者都接受一个 ActiveRecord 模型，如果模型当前有效或可以保存，则返回 true。我们还有 assert_good_value()，其基本形式接受三个参数。第一个参数是 ActiveRecord 模型，第二个是属性，第三个是值。如果给定模型中定义的验证条件下，该值对属性有效，则断言通过。可选的第四个参数由字符串或正则表达式组成，它导致断言检查任何验证错误都不匹配该参数；它将“好的”检查限制为单个验证错误。其对应的方法 assert_bad_value() 正好相反。在这两种方法中，第一个参数是...

