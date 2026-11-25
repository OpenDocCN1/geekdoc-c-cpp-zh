

DOM ID 可以是静态的，也可以是计算得出的，如本示例所示：

```
assert_select_rjs :replace, dom_id(@project)
```

如果相关的控制器调用返回一段 RJS JavaScript 代码片段，且该片段包含对 RJS replace() 方法的调用，其 DOM ID 与 dom_id(@project) 匹配，则该断言通过。这并不断言——暂时——正在注入到该 DOM 元素中的文本内容。如果第一个参数是 RJS 方法 :insert，则第二个参数可以是插入位置（:top、:bottom、:before 或 :offset），在这种情况下，只有当该方法和位置是从 RJS 中调用时，断言才会通过。如果没有位置参数，则对给定 DOM ID 的任何插入都会匹配。

assert_select_rjs() 中的断言可以设置得更宽松。如果没有方法符号，则对该 DOM ID 的任何 RJS 调用都会通过断言。如果 assert_select_rjs() 没有任何参数，则只要输出中进行了任何 RJS 调用，断言就会通过——就实际表达有用内容而言，这并不是最有帮助的断言。

不过，显然，如果你能指定发送回客户端页面的 HTML 细节，RJS 断言会更有价值，或者至少更详细。为了实现这一点，你需要向 assert_select_rjs() 传递一个块。作为块容器，assert_select_rjs() 的行为与普通的 assert_select() 完全相同，这意味着你可以在块中放置 assert_select() 调用，它们将针对从发送到客户端的 RJS 调用中提取的 HTML 进行求值。

```
assert_select_rjs :replace, dom_id(@project) do
  assert_select "div#project_name", :text => @project.name
end
```

除了测试 RJS 调用的存在之外，前面的代码片段还测试了用于替换现有文本的 HTML 是否包含一个以 @project.name 为内容的 div 元素。这适用于任何与向浏览器发送文本相关的 RJS 调用——例如，remove() 不需要块调用。

如果你碰巧在使用 RJS，那么 RJS 应该像视图一样进行测试，而且由于 RJS 几乎总是表明应用程序逻辑发生了变化，这意味着 RJS 调用几乎总是应该有测试。测试需要多详细取决于你——通常我确实会测试返回到浏览器的文本的具体内容，但大多数时候，我只在调用比较简单时才使用 RJS。当调用变得更复杂时，我们会转而使用实际的 JavaScript，它需要自己的测试框架。

### 10.2 使用 Jasmine 从 Rails 测试 JavaScript

一旦你摆脱了 RJS 辅助轮，开始骑上那辆名为实际 JavaScript 的“大孩子自行车”，测试的尴尬就显而易见了。许多 JavaScript 测试框架在浏览器中运行，这当然有助于确保在该浏览器中的保真度，但对于 TDD 风格的紧密反馈测试来说，却又慢又笨拙。要是你能同时在两种模式下工作就好了……好吧，你可以，使用一个名为 Jasmine 的 JavaScript BDD 测试框架，以及一个将 Jasmine 包装在 Ruby 中的 gem 和另一个生成更友好命令行输出的 gem。

如果你在使用 Jasmine，那么采用不干扰式 JavaScript 风格编写会让你更加满意，我将其定义为将 JavaScript 与 HTML 标记分离。以不干扰式编写 JavaScript 时，HTML 页面主体中不会指定任何 JavaScript 行为。相反，事件处理程序会在其他地方编写的函数中绑定到 DOM ID，并在页面加载时注入到页面中。

不干扰式风格有许多优势——一般来说，它将浏览器客户端 JavaScript 开放到完整的现代软件技术范围。就我们在此的目的而言，最大的优势是，与 HTML 视图层分离的 JavaScript 更容易隔离和测试。

### 10.3 Jasmine 入门

Rails 版 Jasmine 作为一个 gem 分发，这使你可以在 Rails 应用程序中访问 Jasmine 测试框架。然后你可以使用 gem 'jasmine' 将 Jasmine 添加到 Bundler 的 Gemfile 中，并使用 bundle install 确保一切就绪。安装 gem 后，你可以生成 Jasmine 文件：

```
% bundle exec jasmine init
Jasmine has been installed with example specs.
```

要运行服务器：

```
rake jasmine
```

要使用 Selenium 运行自动化 CI 任务：

```
rake jasmine:ci
```

在 Rails 2 中，启动命令是 script/generate jasmine。

幕后，Jasmine 已经创建了一些文件。它创建了一个 `spec/javascripts` 目录——即使你使用 `Test::Unit`，Jasmine 也会创建一个 `spec` 目录。在该目录中，Jasmine 放置了一个示例文件 `PlayerSpec.js`，你不需要保留它，还有三个你需要保留的其他文件。文件 `helpers/SpecHelper.js` 是 Jasmine 对 `Test::Unit` 的 `test_helper.rb` 的类似物，support 目录中有一个 `jasmine_runner.rb` 脚本和一个 `jasmine.yml` 配置文件。我们稍后会讨论配置文件。

Jasmine 还向 `public/javascripts` 目录添加了两个示例文件，同样，如果你不需要，可以删除它们。最后，它添加了一个定义两个不同任务的 Rake 文件，用于运行 Jasmine。

### 10.4 运行 Jasmine 测试

Jasmine gem 定义了两个任务，让你运行 Jasmine 规范。第一个就是 `rake jasmine`。

```
$ rake jasmine
your tests are here:
    http://localhost:8888/
```

该 Rake 任务使用 Selenium 允许你在浏览器中运行测试。你只需要访问 Rake 任务帮助提供的 [http://localhost:8888](http://localhost:8888) 地址，测试套件就会运行，如下一页所示的图 10.1。²

浏览器内显示会向你展示 Jasmine 套件中的每个测试——绿色表示通过，红色表示失败。点击任何测试或测试组都会重新运行这些测试。

如果你想真正从命令行运行测试，Jasmine 提供了 `rake jasmine:ci` 任务。取决于你对“从命令行”的定义有多严格，这个任务确实从命令行提示符运行测试。算是吧。输出看起来像这样：

```
% rake jasmine:ci
Waiting for jasmine server on 49421...
«Some boring stuff»
==> Waiting for Selenium RC server on port 49427... Ready!
Waiting for suite to finish in browser ...
```

2. 我怀疑如果我每天都要创建新的 Jasmine 项目，这可能会很烦人，但目前，作为作者，我真的很高兴 Jasmine 团队在其通用分发版中提供了一个可运行的示例。

| Jasmine 1.0.1 修订版 126b311b16 | 显示 ✓ 已通过 ☐ 已跳过 |
|---|---|
| 5 个规范，0 个失败，耗时 0.024 秒 完成于 Sun Oct 10 2010 15:17:37 GMT-0500 (CDT) | 运行全部 |
| Player | 运行 |
| 当歌曲已暂停时 | 运行 |
| - 应指示歌曲当前已暂停 | 运行 |
| - 应该可以恢复 | 运行 |
| #resume | 运行 |
| 如果歌曲已在播放，则应抛出异常 | 运行 |
| 应该能够播放一首 Song | 运行 |
| 告诉当前歌曲用户是否将其设为收藏 | 运行 |

图 10.1: Jasmine

- Player
  - 应该能够播放一首 Song
  - 告诉当前歌曲用户是否将其设为收藏

- Player 当歌曲已暂停时
  - 应指示歌曲当前已暂停
  - 应该可以恢复

- Player#resume
  - 如果歌曲已在播放，则应抛出异常

耗时 0.048983 秒

从那个会话记录中你看不到的是，Jasmine 任务实际上已经打开了一个 Firefox 浏览器，正在该浏览器中运行测试，并将结果报告回终端会话。如果你有一个失败的测试，你会看到一个指向有问题行的堆栈跟踪。由于该任务需要启动 Jasmine 服务器、Selenium 远程服务器和 Firefox 浏览器窗口，你可以安全地推断，实际运行测试所需的 0.048 秒只是该任务从开始到结束所花费总时间的很小一部分。

正如 ci 后缀所表明的，这个任务旨在集成到你的持续集成服务器中，每当代码库有新的签入时都会运行。如果你想要稍微

