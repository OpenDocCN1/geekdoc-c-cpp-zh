

使用 HTTP 模拟方法，你可以使用任何 Rails 能通过方法 `url_for()` 转换为 URL 的对象。参数可以是哈希或资源对象，如 `get url_for(:tasks, :one)`。

所有 HTTP 请求方法的第二个参数都是一个参数哈希。在集成测试中，使用第二个参数是添加参数的首选机制，而不是为 URL 构建查询字符串或使用复杂的 `url_for()` 调用。第三个参数（很少使用）包含你想为请求设置的任何任意 HTTP 头。与控制器方法一样，`xhr()` 方法的第一个参数指定 HTTP 动词，然后按顺序包含与其他请求方法相同的参数。

默认情况下，集成测试请求不会跟随重定向。但是，除了 `xhr()` 之外的每个方法都有一个 `via_redirect` 变体，例如 `post_via_redirect()`，它会执行请求并跟随所有重定向，直到得到一个不是重定向的结果。沿途遇到的所有会话更改都会进入会话对象，要测试的输出将是最终目的地的输出。如果你想在测试内部不那么自动地控制重定向行为，集成测试方法 `follow_redirect!()` 会，正如你所料，恰好跟随一个重定向，如果上一个请求没有以重定向结束，则会引发异常。你可以使用集成测试方法 `redirect?()` 来判断上一个请求是否是重定向。¹

还有两个方法允许你更改测试中所有未来请求的设置。`https()` 方法将使所有未来的请求表现得好像使用了 HTTPS。请注意，这不会实际加密任何内容，因为并没有真正的服务器请求被发出，但任何依赖于请求安全性的控制器端逻辑都将得到适当的测试。切换回非 HTTPS 请求是通过 `https(false)` 完成的。同样，多主机托管的应用程序可以使用 `host()` 方法进行测试。如果你的应用程序有依赖于子域的逻辑，你可以使用类似 `host('blog.railsrecipes.com')` 的行来回切换。

请注意，与控制器测试不同，集成测试不允许你将会话值传递给请求方法。你可以直接通过 `session()` 方法设置会话的初始状态，该方法返回一个哈希——例如 `session[:user_id] = 3`。你应该仅使用此机制来设置会话数据的初始状态。在实际测试期间，你应该让会话由正在测试的控制器操作隐式设置。

## 13.3 模拟多部分交互

集成测试的一般结构非常简单：进行一系列控制器调用，并验证一切都按计划进行。

成功进行集成测试的关键在于认识到，集成测试的目的与控制器和模型测试中已存在（或将存在）的详细测试不同。集成测试用于验证整个应用程序的端到端行为，而不是用于测试代码的内部工作原理。试图用集成测试来承担单元测试的角色，不仅会使编写集成测试变得更加困难，而且在对应用程序进行合理更改时也会导致更多测试失败。

在开发过程中，集成测试的目的是验证在较大整体的不同部分之间传递的数据是否被正确保存和正确使用——你试图避免测试缺口。将集成测试用作验收测试的目的是对应用程序的行为进行高级别验证。在这两种情况下，你都不需要了解输出的特定 HTML 或模型后端的详细信息——那是实际功能测试或单元测试的工作。你试图测试系统的整体行为，而无需担心实现细节。

那么，集成测试应该是什么样子呢？让我们从第 3 章《编写你的第一个测试》第 42 页的 Huddle 项目（每日站会支持工具）中编造一个例子。假设有许多页面，用户可以在其中点击复选框并将用户添加到要关注的人员列表中。在某个时刻，用户可以进入一个列出当前所有关注人员的页面，从而查看他们的当前状态或发送消息或其他操作。

使用以下命令创建集成测试：

```
$ script/generate integration_test add_friends
```

你的骨架测试如下所示：

```
require 'test_helper'

class AddFriendsTest < ActionController::IntegrationTest
  fixtures :all

  # Replace this with your real tests.
  test "the truth" do
    assert true
  end
end
```

假设所有这些控制器方法实际上都存在，集成测试的初步版本可能如下所示（请注意，目前项目中并不存在使其通过的任何代码）：

```
test "add friends" do
  post "sessions/create", :login => "quentin", :password => "monkey"
  assert_equal(users(:quentin).id, session[:user_id])

  get "users/show", :id => users(:quentin).id
  xhr :post, "users/toggle_interest", :id => users(:aaron).id
  assert_equal [users(:aaron).id], session[:interest]

  get "users/show", :id => users(:old_password_holder).id
  xhr :post, "users/toggle_interest",
    :id => users(:old_password_holder).id
  assert_equal users(:aaron).id, users(:old_password_holder).id.sort,
    session[:interest].sort

  # testing removal from the session
  xhr :post, "users/toggle_interest",
    :id => users(:old_password_holder).id
  assert_equal users(:aaron).id, session[:interest]

  get "users/show", :id => users(:rover).id
  assert_select "div.interest" do
    assert_select div, :text => "Aaron", :count => 1
    assert_select div, :text => "Old", :count => 0
  end
end
```

该测试与控制器测试类似，因此活动应该相对清晰；它在进行一些站点遍历，偶尔向服务器发起 Ajax 调用以添加或删除感兴趣的人，然后检查会话是否符合预期。最后，我们对输出进行了足够的测试，以确保会话中的值确实被使用。

在实际系统中，你可能希望将这个长测试重构为一些较短的方法，这些方法封装了调用及其相关的一些断言。集成测试似乎鼓励创建相当精巧的机制，以便快速定义复杂的用户行为——当这种做法被推向逻辑结论时，就会产生 Webrat 或 Capybara（参见第 14 章，*使用 Webrat 和 Capybara 编写更好的集成测试*，第 224 页）。下面是一个示例方法，它接受一个用户和会话中已存在的预期用户列表。该方法模拟 Ajax 切换调用，并确认会话与预期列表匹配：

```ruby
def toggle_user(user_symbol, initial_user_expectation)
  new_friend = users(user_symbol)
  xhr :post, "users/toggle_interest", :id => new_friend.id
  expected_users = initial_user_expectation.map { |sym| users(sym).id }
  assert_equal expected_users.sort, session[:interest].sort
end
```

该方法的调用方式如下（请注意，参数都是 fixture 列表中的符号名称，在方法中会被转换为用户实例）：

```ruby
toggle_user(:aaron, [:aaron])
toggle_user(:old_password_holder, [:aaron, :old_password_holder])
```

使用这种常见的公共因子分解，会对你编写集成测试的速度产生巨大影响。

## 13.4 模拟多用户交互

集成测试还有一个绝招。每个集成测试都有一个隐式会话来支持所有控制器调用。这很好，但如果你想测试两个或多个连续或同时会话的集成，该怎么办？这是一个常见问题，例如，在社交网络站点中，用户可能正在相互通信。

幸运的是，可以创建任意数量的不同会话，并针对其中任何一个验证值。通过调用方法 `open_session()`，你会得到一个独立的会话，它拥有自己的实例变量集，你可以对其发出请求并执行断言。示例可能如下所示：

```ruby
test "user interaction" do
  aaron_session = open_session
  quentin_session = open_session
```

1. `redirect?()` 的实现是 `status/100 == 3`。我纠结于这是否聪明。

