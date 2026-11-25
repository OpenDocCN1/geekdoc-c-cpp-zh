

第二个是指当编辑表单实际提交时发生的情况：

```
Download huddle3/features/manage_users_and_projects.feature
Scenario: See users in project edit
  Given I am on the edit page for "Conquer The World"
  When I check "alpha"
  And I press "Update"
  Then I am taken to the show page for "Conquer The World"
  And I should see "alpha@example.com"
  And I should not see "beta@example.com"
```

Cucumber场景具有包含三个部分的基本结构：Given表示操作的前置条件；When表示更改应用程序状态的用户操作；Then验证状态变更的结果。以And开头的行属于其最近的前置子句。不过，大部分情况下，Given、When和Then之间的区别是为了人类；Cucumber不要求步骤按特定顺序排列，Given/When/Then标题也不用于确定匹配哪个步骤定义。

显然，Background子句中的项目都应为Given。至于每个子句的其余部分，基本上是自由形式的；是步骤定义赋予了它们结构。哦——Background子句中看起来像表格的东西。猜猜看？它是一个表格，这是为Cucumber功能定义一组数据的首选方法，而不是使用fixtures或factories。

碰巧的是，现在可以使用rake cucumber命令执行此功能。但是，目前我们必须注释掉app/controllers/application_controller.rb中的before_filter :require_user_line。（我们将在第15.6节“使用Cucumber的登录和会话问题”，第251页看到如何从Cucumber处理登录。）运行功能目前还不会产生太多结果。

每个场景都会逐步运行：如果你的终端支持，结果会按成功、失败、因先前失败而跳过以及未定义进行颜色编码。以下是足以了解大意的输出：

```
$ rake cucumber
UUUUUUU--UU--U--
2 scenarios (2 undefined)
15 steps (7 skipped, 8 undefined)
0m0.022s
```

最后，你会得到一个摘要。“15 steps”是每个测试中背景部分的步骤计数：两个场景定义了11个步骤，然后两个背景步骤运行两次，总共15个步骤。之后，你会得到一些方便的样板描述，用于未定义的步骤，适合直接粘贴到步骤定义页面。

你可以使用这些代码片段为未定义的步骤实现步骤定义：

```
Given /a project named "([\w ]+)"/ do |arg1|
  pending # express the regexp above with the code you wish you had
end

Given /the following users$/ do |table|
  # table is a Cucumber::Ast::Table
  pending # express the regexp above with the code you wish you had
end
```

«许多其他未定义的步骤»

## 15.3 编写Cucumber步骤定义

需要为每个未定义的步骤创建步骤定义。Cucumber在运行时会尽最大努力为未定义的步骤创建有用的步骤定义骨架。我们可以将这些骨架直接粘贴到features/step_definitions/users_and_projects_steps.rb文件中，至少作为一个开始。

如示例所示，每个步骤定义都以定义匹配哪些步骤的正则表达式开头。当找到匹配的步骤时，会执行附加到该步骤定义的块。正则表达式中始终由括号标记的组会作为参数传递给块，这使得单个步骤定义可以匹配许多不同的步骤。由于我们希望此步骤实际创建一个项目，我们需要告诉Cucumber如何完成该创建：

```
Download huddle3/features/step_definitions/users_and_projects_steps.rb

Given /a project named "(.+?)"/ do |project_name|
  @project = Project.create!(:name => project_name)
end
```

## 运行Cucumber

cucumber-rails gem提供了三个独立的Rake任务来运行Cucumber：rake cucumber（也称为rake cucumber:ok）是默认任务。这将运行所有未标记为@wip或“工作中”的功能。参见第15.7节*使用标签注释Cucumber功能*，第252页。

或者，你可以使用rake cucumber:wip命令仅运行正在进行中的功能，该命令运行所有标记为@wip的场景。cucumber:wip任务还具有与名为wip的Cucumber命令行选项相同的行为，即它期望所有测试都失败——否则它们就不是“工作中”了。如果标记为wip的场景超过三个，cucumber:wip任务也会失败，尽管你可以通过编辑config/cucumber.yml文件中的默认选项来更改此参数。

你可以使用rake cucumber:all任务同时运行正在进行中和未进行中的任务，该任务将运行所有场景。或者，你可以运行rake cucumber:rerun，首次调用时将运行整个套件并记录哪些场景失败。如果有已知的失败场景，后续的rake cucumber:rerun运行将自动限于失败场景，直到它们通过。

你也可以直接使用cucumber命令行脚本以获取更多选项，包括指定要运行的标记场景的功能。有关此内容的更多信息在第15.7节*使用标签注释Cucumber功能*，第252页。可以通过更改存储在config/cucumber.yml文件中的参数来调整Rake任务的进一步行为。

此步骤定义匹配步骤`Given` a project named '征服世界'。正则表达式组表示法导致“征服世界”作为参数传递给块，最终成为添加到数据库的新项目的名称。将该项目分配给@project允许从其他步骤访问该项目，尽管你需要小心处理实例变量。创建太多实例变量会使步骤更加相互依赖，因此在多个场景中重用步骤会更具挑战性。

使用Cucumber时，我喜欢一步一步来。定义步骤，然后添加使步骤通过所需的任何常规测试和代码。（至少，这是本周我使用Cucumber的工作方式。它非常灵活，我的工作流会变化。）换句话说，Cucumber场景中失败的行会以与失败的Rails测试触发应用程序代码相同的方式触发常规Rails测试。有时这意味着回到Cucumber并对场景进行一些更改，尤其是在设置可用数据时。

此步骤已通过。让我们继续。下一步是`And` the following users。步骤定义如下：

下载`huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^the following users$/ do |user_data|
  User.create!(user_data.hashes)
end
```

从最明显的一点开始，尽管该步骤实际上是在场景中用*And*引入的，因为它实际上是`Given`子句的一部分，但我们使用`Given`步骤定义来描述它。

此定义的主体展示了如何使用表格数据。数据作为自定义Cucumber对象传入；在对象上调用`hashes()`会将对象转换为哈希数组，键对应表格的第一行，值依次对应每个剩余行。使用功能中编写的表格，这意味着将创建两个用户，登录名为*alpha*和*beta*。此步骤也已通过。

继续进入实际场景，我们再添加一个给定条件：`Given`用户*alpha*是项目的成员。这是另一个相对容易的步骤，无需太多额外工作即可通过：

下载`huddle3/features/step_definitions/users_and_projects_steps.rb`

```ruby
Given /^that user '(.*)' is a member of the project$/ do |login|
  User.find_by_login(login).projects << @project
end
```

