

## 14.2 使用验收测试啮齿类

Webrat 和 Capybara 是两个相对简单的库，主要有两个用途：第一，在集成测试或验收测试中提供一种易于指定表单输出和用户交互的 DSL；第二，提供一种同样简单的方式来指定交互的预期输出。

这些啮齿类库的标志性特点是其在测试中指定表单和链接元素时的灵活性；这种灵活性在稍后列出的所有核心 API 方法中都保持一致。在 Webrat 或 Capybara API 方法中，你使用一个字符串来标识要操作的元素。该字符串称为 *字段标识符* 或 *定位器*，可以通过以下三种方式之一匹配 DOM 元素：

- 关联标签的文本（对于锚标签，则是标签内的文本）
- DOM ID
- 表单字段名（对于锚标签，则是 HTML title 属性）

如果字段标识符是正则表达式，Webrat 将根据正则表达式正确查找匹配的字段，适用于除表单字段名以外的任何这些属性。Capybara 与 XPath 实现关系更为紧密，不接受正则表达式。Capybara 的 XPath 后端还意味着 Capybara 查找区分大小写，而 Webrat 查找不区分大小写。

以下 HTML 片段在 Webrat 或 Capybara 中可作为 "Phone Number"、'phone' 或 'user[phone]' 访问。

```html
<label for="phone">Phone Number</label>
<input id="phone" name="user[phone]" />
```

这些库中另一个一致的元素是，所有通过字段标识符操作表单元素的方法也用于验证元素的存在——如果库找不到匹配的表单元素，测试将失败。

你与 Webrat 或 Capybara 的大部分交互是通过以下九种方法进行的：

- `attach_file(field_locator, path, content_type = nil)`
  模拟向多部分表单附加文件。field_locator 是如前所述接收文件的字段。path 是本地文件的路径，content_type 是可选的 MIME 类型。Capybara 版本不接受第三个参数。

- `check(field_locator)`
  断言与 field_locator 匹配的字段是复选框，并将复选框更改为选中状态。

- `choose(field_locator)`
  与 check() 类似，但用于单选按钮。同一组中的任何其他单选按钮随后将被取消选择。

- `click_button(value = nil)`
  单击提交按钮；如果传递了 value，则将其用作字段定位器来查找按钮。在 Webrat 中，如果没有 value，则单击页面上的第一个按钮。在 Capybara 中，定位器值是必需的。

- `click_link(text_or_title_or_id, options = {})`
  单击由第一个参数指定的锚链接。text_or_title_or_id 参数类似于字段定位器，但它会匹配锚标签的文本，以及 DOM ID 或 HTML title 属性。一个特点是，对于文本或标题，Webrat 执行子字符串文本匹配，但 DOM ID 必须完全匹配。Webrat 会智能地处理文本中的 `&nbsp;`，将其视为空格，并且足够智能以跟随伪造 HTTP 动词的 Rails JavaScript（但不够智能以跟随 Rails link_to :remote() 调用）。我们稍后将详细讨论 Capybara 和 JavaScript。

  在 Webrat 中，你可以通过传递 :method 选项来覆盖 HTTP 动词，并可以通过传递 :javascript => false 来禁用 Rails HTTP 检查。类似的 click_link_within() 接受 CSS 样式选择器和文本或标题作为参数，仅当与选择器匹配的 DOM 元素中存在匹配的链接时才单击该链接。

  Capybara 具有限制范围的不同方式且不接受可选参数。Capybara 也不对 `&nbsp;` 参数执行任何特殊处理。

- `fill_in(field_locator, options = {})`
  此方法有一个选项，并在每次调用中使用，例如 `fill_in('Email', :with => 'rails@...')`。它查找与字段定位器匹配的输入字段或文本区域，并在最终提交表单时将该字段的值设置为 :with 选项。

- `save_and_open_page()`
  这是一个非常有用的方法，用于诊断未按预期工作的测试。它将当前响应（包括 fill_in 等其他方法的任何 DOM 更改）保存到文件，然后在默认浏览器中打开。2 这在 Cucumber 测试中也很有用。

- `select(option_text, options = {})`
  大多数时候也会与选项一起使用，例如 select("Automotive", :from => "industry")。此方法会使带有给定显示文本的 HTML option 成为其选择菜单中的选中选项。如果指定了 :from 选项，则将其用作选择框的字段定位器。

- `select_date(date_to_select, options = {})`
  `select_date(time_to_select, options = {})`
  `select_time(time_to_select, options = {})`
  这三个方法仅在 Webrat 中可用，允许你一次性指定一整套日期/时间选择器，假设你的表单使用 Rails 默认的日期和时间选择器。大多数 JavaScript 选择器会给你一个文本字段，你可以通过 fill_in() 来操作它。:from() 选项的用法与 select() 相同，这些方法都共享一个 :id_prefix 选项，该选项匹配创建日期字段时指定的前缀。

- `uncheck(field_locator)`
  check() 的反向操作。

- `visit(url = nil, http_method = :get, data = {})`
  使用指定的 HTTP 动词向指定 URL 创建浏览器请求，并将 data 参数中的键值对作为参数传递。通常，你会在测试开始时使用此方法；后续请求将由 click_button() 或 click_link() 触发。在 Capybara 中，方法签名是 visit(path, attributes = ())，且 HTTP 动词预设为 GET。

2. Webrat 文档称打开仅在 Mac OS X 上有效，但 Webrat 使用的 gem（Launchy）的文档似乎没有提出类似主张。有关 Linux 说明，请参见 http://rubyminds.com/using-webrats-save_and_open_page-on-linux。

## 14.3 简要示例

在第 13.3 节 *模拟多部分交互*，第 218 页中，我们看到了一个使用 Rails 核心集成测试功能来测试向 Huddle 添加朋友的集成测试示例。让我们来看看该测试以更“啮齿类”风格可能是什么样子。以下是使用 Webrat 的测试。这可能有几种不同的方式：

```
test "add friends" do
  visit login_path
  fill_in :login, :with => "quentin"
  fill_in :password, :with => "monkey"
  click_button :login
  assert_equal(users(:quentin).id, session[:user_id])

  visit users_path(users(:quentin))
  click "toggle_for_aaron"
  assert_equal users(:aaron).id, session[:interest]

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id, users(:old_password_holder).id].sort,
    session[:interest].sort

  visit users_path(users(:old_password_holder))
  click "Toggle"
  assert_equal [users(:aaron).id], session[:interest]

  visit users_path(users(:rover))
  assert_select "div.interest" do
    assert_select "div", :text => "Aaron", :count => 1
    assert_select "div", :text => "Old", :count => 0
  end
end
```

与基本集成测试相比，这个测试有几个有趣的地方。

这个测试比原始测试具有更多的验收测试风格。语言已经改变，从类似应用程序的语言（如 `get 'users/show', :id => users(:quentin).id`）转向了稍微更偏向用户级的语言 `visit users_path(users(:quentin))` 和 click "Toggle"。[^3] 与原始集成测试从代码中直接进行服务器调用不同，这个测试基于模拟表单提交和用户

[^3]: 我想这不太会有什么区别，但你可以假设我指的大写的 “Toggle” 是文本标签，而小写的 “toggle_for_aaron” 是 DOM ID。

