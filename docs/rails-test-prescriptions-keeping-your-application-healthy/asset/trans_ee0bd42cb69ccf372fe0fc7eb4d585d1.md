

点击。在像第 2–5 行中的登录这样的情况下，这会使代码更加冗长。然而，它使测试从头到尾对整个堆栈进行了更完整的练习。

差不多。因为这里有一个关键点：与原始测试相比，这个测试作弊了。在原始的普通集成测试中，切换调用全都是触发 Ajax 响应的 xhr() 调用。然而，Webrat 不处理 Ajax（除非，如我们将在第 14.4 节“Webrat 和 Ajax”（第 232 页）中看到的那样，你将其配置为运行速度慢得多的 Selenium 测试）。在这种情况下，Webrat 测试假设切换方法链接即使从非 Ajax 链接调用，也仍会返回相同的值。

Capybara 和 Webrat 各自都有用于在 Test::Unit 和 RSpec 风格中断言输出的方法。Webrat 对于 Test::Unit 有以下方法：

```
assert_contain("text")
assert_not_contain("text")
assert_have_selector("selector", :attribute => "something")
assert_have_no_selector("selector", :attribute => "something")
assert_have_xpath("xpath")
assert_have_no_xpath("xpath")
```

在 RSpec 中则如下所示：

```
response.should contain("text")
response.should_not contain("text")
response.should have_selector("selector", :attribute => "something")
response.should_not have_selector("selector", :attribute => "something")
response.should have_xpath("xpath")
response.should_not have_xpath("xpath")
```

contain 方法仅在输出中搜索文本（响应体是所有 Test::Unit 方法中输出的隐式来源）。选择器方法与 assert_select() 类似，但有两点不同。这些方法不使用 :text 选项来指定内容，而是使用 :content，并且任何 HTML 属性都不需要在选择器中指定，而是可以作为键/值对参数指定，如 assert_have_selector("a", :href => /solr/)。参数的值部分可以是字符串或正则表达式。

Capybara 有一组略有不同的用于指定输出的工具。默认情况下，这些工具基于 XPath，但如果你和我一样更习惯使用 CSS 选择器，你可以通过在测试的某处（例如在 setup 块中）放置代码行 Capybara.default_selector = :css 来将 CSS 设置为默认值。前一个测试的最后几行在 Capybara 中可能如下所示：

```
within("div.interest") do
  page.has_css?("div", :text => "Aaron", :count => 1)
  page.has_no_css?("div", :text => "Old")
end
```

CSS 默认选择器值仅适用于 within() 方法。在这种情况下，within() 的作用与外部 assert_select() 块相同；也就是说，它检查选择器的存在性，并将块内的搜索限制在匹配标签内的页面部分。在 Capybara 中，within() 不限于与查询方法一起使用，还可以放在交互方法周围，以将其搜索限制在页面的特定部分。

Capybara 的整体查询方法略有不同。通用方法也名为 has_selector?()。该方法接受 CSS 选择器或 XPath 表达式，但不像 Webrat 方法那样接受任意 HTML 属性作为选项。它确实接受 :count 和 :text 选项作为基本选项，还接受 :visible 选项，可以设置为 true 或 false，并根据显示状态进行过滤。Capybara 还定义了 has_css?() 和 has_xpath?()，两者都只是委托回 has_selector?()。Capybara 有一个 has_content?()；与 Webrat 方法类似，它在页面中搜索文本。

所有这些方法都有相关的否定版本，例如 has_no_selector()。由于这些方法定义在页面对象上，并且是带问号的布尔值，RSpec 的常规魔法重命名允许它们作为 RSpec 匹配器使用，如下所示：

```
within("div.interest") do
  page.should have_css?("div", :text => "Aaron", :count => 1)
  page.should_not have_css?("div", :text => "Old")
end
```

Capybara 还定义了一组针对特定元素的特定匹配器方法。所有这些都接受一个字符串参数，即 Capybara 定位器，因此匹配 DOM ID 或元素文本，并且所有这些都有相关的否定方法。

- has_button?
- has_checked_field?
- has_content?
- has_field?
- has_link?
- has_select?
- has_table?
- has_unchecked_field?

## 14.4 Webrat 和 Ajax

当在 Rails 中运行时，Webrat 有一个明显的致命弱点。它没有自己的 JavaScript 解释器，因此你加载的页面、点击的链接或填写的表单中的任何 JavaScript 都会被悄然忽略。在尝试测试具有任何类型的显著 Ajax 或 JavaScript 组件的应用程序时，这是一个限制。

作为部分解决方法，Webrat 可以使用 Selenium 或 Watir 通过浏览器内验证来驱动测试。你必须安装想要使用的工具，并且需要为 selenium 类型设置 Rails 环境，这意味着要有 database.yml 列表和 config/environments 中的一个文件。在该环境或测试文件的某处，你需要以下配置代码：

```
Webrat.configure do |config|
  config.mode = :selenium
end
```

你可以在同一个 configure 块中使用 config.application_port 方法设置 Selenium 监听的端口；避免使用 Selenium 的默认端口 4444。

在此配置下，Webrat 将运行一个 Mongrel 服务器并通过 Selenium 模拟浏览器交互，从而允许你测试 JavaScript。[^4]

4. (Thanks to the Webrat wiki at http://wiki.github.com/brynary/webrat/selenium for these instructions.)

## 14.5 Capybara 和 Ajax

Capybara 对 Ajax 测试采用了略微更先进的方法。尽管它仍然不支持通过 Rails 默认堆栈进行 Ajax，但它确实为两个可以在不需要浏览器窗口的情况下运行 JavaScript 的工具提供了驱动程序。Capybara 可以利用 Celerity，它是一个在 JRuby 下运行的无头浏览器模拟器（参见 http://celerity.rubyforge.org/），或者，在你很可能不使用 JRuby 的情况下，还有 Culerity（有关信息和安装详情，请参见 http://github.com/langalex/culerity），它旨在在常规测试堆栈中运行并为你的 JavaScript 请求生成一个 JRuby/Celerity 进程。

你可以通过代码行 `Capybara.default_driver = :culerity` 更改 Capybara 中的默认驱动程序，其中有效的驱动程序是 `:celerity`、`:culerity`、`:rack_test` 和 `:selenium`。RackTest 驱动程序用于 Capybara 测试运行在其中的任何 Rack 应用程序，包括 Rails。你可以通过使用诸如 `Capybara.current_driver = :selenium` 这样的代码行来为单个测试覆盖驱动程序，然后使用 `Capybara.use_default_driver` 返回默认值。这样，你就只需为真正需要的测试指定慢速 JavaScript 驱动程序。在第 15 章 *使用 Cucumber 进行验收测试*（第 235 页）中，我们将看到 Capybara 还允许你在 Cucumber 中按测试管理驱动程序。

Capybara 还有一个管理 Ajax 的额外技巧。从定义上讲，Ajax 调用是异步的。在网页中这很好，因为这意味着整个页面在等待结果时不会挂起。但对于测试来说这是一个问题，因为测试不会等待结果。由于测试通常不会等待，那些可能取决于 Ajax 调用已完成的断言可能会失败，因为测试的速度比 Ajax 调用快。

Capybara 通过在测试中插入等待周期来解决这个问题。本质上，任何 Capybara 查询调用（例如 `has_css?()`）都会继续检查页面，直到预期的 DOM 元素出现或两秒钟过去——此时测试会无奈地举起双手并失败。如果你有特别慢的 Ajax 元素且出于某种原因无法加快它们，你可以使用 `Capybara.default_wait_time = 3` 更改等待时间；右侧是超时秒数。

这在测试文本移除时会导致一个奇怪的陷阱。如我们在第 14.3 节 *简短示例*（第 229 页）中看到的那样，Capybara 提供了显式的否定方法，例如 `has_no_css?()`。你应该始终使用否定方法，而不是类似 `!has_css?` 的东西。[^5] 其原因是 Capybara 的等待行为。假设你正在测试 Ajax 调用从页面中移除一个 DOM 元素。当调用否定方法 `has_no_css?()` 且 Ajax 方法尚未返回时，元素可能仍然存在，但否定方法知道要等待并再次检查元素的移除。如果你错误地使用正方法 `has_css?()`，该方法会看到相关元素存在并立即停止等待，因为正

5. 在 RSpec 中，你应该避免使用 `should_not have_css`。

