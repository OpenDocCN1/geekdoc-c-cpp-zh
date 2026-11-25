
## 使用 Fixtures 和 Factories 创建模型测试数据

Ruby on Rails 支持自动化测试最有价值的方式之一，是使用易于创建的数据，这些数据可供系统中所有测试访问，无论你何时何地编写这些测试。对于经验丰富的 Rails 程序员来说，有时很难回想起 YAML fixtures 曾经多么令人兴奋。你只需设置一次数据？用简单的格式？而且它始终都在？太棒了。

随着时间的推移，对 fixtures 的热情会稍有减退，但 fixtures 仍然是将数据放入测试的一种快速简便的方法。在本章中，我们将讨论如何使用 fixtures，然后讨论 fixtures 的问题。Fixtures 的许多缺陷已通过各种使用 *factory* 模式创建数据对象的工具得到解决。我们将讨论这些 factory 工具以及使用它们与使用 fixtures 的区别。

### 6.1 定义 Fixture 数据

一个 *fixture* 是测试开始时已知存在的基线或固定状态。固定状态的存在使得可以编写基于该特定数据集做出假设的测试。在 Rails 中，开箱即用的 fixtures 定义在一组 YAML 文件中，这些文件会自动转换为 ActiveRecord 对象，并在每个测试中加载。

在正常情况下，应用程序中的每个模型都会有一个关联的 fixture 文件。Fixture 文件采用 YAML 格式，这是一种数据描述格式，常被用作比 XML 更易于输入的替代方案。¹ YAML 语法的细节远超本书范围，且与 fixtures 大体无关——YAML 包含许多我们无需关心的高级功能。

Fixture 文件中的每个条目都以该条目的标识符开头，后跟该条目的属性。以下示例包含假设的 User 类的两个条目，并将放在 test/fixtures/users.yml 中：

```
fred:
  first_name: Fred
  last_name: Flintstone
  email: flintstone@slaterockandgravel.com

barney:
  first_name: Barney
  last_name: Rubble
  email: bubble@slaterockandgravel.com
```

YAML 语法在某些方面让人联想到 Python，既包括用于分隔键值对的冒号（这也是 Ruby 1.9 的一个特性），也包括使用缩进来标记每个条目的边界。第 6 行 barney: 向外缩进两个空格，这向 YAML 解析器指示一个新条目已开始。字符串不需要用引号括起来，尽管如果你觉得这样更易读，加上引号也无妨。² 多行字符串可以通过在属性名所在行放置一个管道字符（|）来指定。然后可以在接下来的几行中编写多行字符串；每一行都必须相对于属性名所在行进行缩进。再次强调，向外缩进表示字符串的结束。

```
fred:
  first_name: Fred
  last_name: Flintstone
  description: |
    Fred is very tall.
    He is not very small.
```

Rails fixture 创建过程使用数据库中的信息将值强制转换为正确的类型。我使用 SQL 格式（yyyy-mm-dd）编写日期，尽管任何 Ruby 的 Date.parse() 可读取的格式都可以。

1. YAML 代表 Yet Another Markup Language，你可能已经知道了。

2. 如果 YAML 解析器会认为字符串存在歧义（例如字符串本身包含冒号后跟一个空格），则需要在字符串周围加上引号。

引入每条记录的标识符随后用于在测试中访问单个 fixture 条目。假设这是 User 类，你可以在整个测试套件中分别通过 `users(:fred)` 和 `users(:barney)` 检索这些条目。除非你喜欢琢磨 `users(:user_10)` 有什么特别之处，否则我建议使用有意义的条目名称，尤其是针对暴露特殊情况的条目：`users(:user_with_no_first_name)`。

一种较旧的机制允许将 fixture 访问为实例变量（在此例中为 `@fred` 和 `@barney`），可以通过在 `test/test_helper.rb` 文件中设置 `self.use_instantiated_fixtures = true` 来启用。这种样式大多已被弃用：它相当慢，并且在加载所有 fixtures 时，要求所有 fixture 条目在所有类中都有不同的名称。然而，该功能仍然存在，你可能偶尔会在（非常）旧的遗留代码中看到它被使用。

与创建 ActiveRecord 模型的常规方式不同，YAML 数据会直接转换为数据库记录，而不经过常规的 ActiveRecord 创建方法。（为了明确，当你在测试中使用数据时，那些是 ActiveRecord 模型——只有将数据最初创建到数据库的过程绕过了 ActiveRecord。）这意味着你不能像在 `create()` 调用中那样，在 fixture 中使用模型的任意方法作为属性。Fixture 属性必须是实际的数据库列，或是在模型中明确定义的 ActiveRecord 关联。从模型中删除数据库列却忘记从 fixtures 中移除它，是导致每个测试都报错的好方法。Fixture 加载机制也会绕过你在 ActiveRecord 上创建的任何验证，这意味着除非你亲自显式测试每个 fixture，否则无法保证加载时 fixture 数据的有效性。

你不需要为 fixture 指定 `id`（尽管如果你愿意也可以）。如果不显式指定 `id`，则会根据条目的 YAML 标识符名为你生成 `id`。如果允许 Rails 生成这些 `id`，你还会获得一个附加好处：一种更简单的方式来指定 fixture 对象之间的关系。如果你的模型与另一个 fixture 文件中的模型有关系，则可以使用关系名称和另一文件中 YAML 条目的标识符来引用该对象。换句话说，如果我们有一个包含以下内容的 `company.yml`：

```yaml
slate:
  name: SlateCo
```

并且我们还有一个 belongs_to :company 的 user 模型，那么我们可以在 user.yml 文件中执行以下操作：

```
fred:
  first_name: Fred
  last_name: Flintstone
  company: slate
```

如果关系是 has_many，则关系中的多个值可以指定为逗号分隔的列表。即使两个对象通过连接表处于 has_and_belongs_to_many 关系中，这也是成立的，尽管 has_many :through 关系确实需要显式指定连接模型条目。

```
fred:
  first_name: Fred
  last_name: Flintstone
  company: slate
  roles: miner, digger, dino_wrangler
```

这非常方便，并且比旧功能有了巨大的改进，旧功能要求所有 id 列都必须显式填充为另一个模型的 id 号。

Fixture 文件也会被解释为 ERb 文件，这意味着你可以拥有像这样的动态属性：

```
fred:
  last_login_time: <%= 5.days.ago %>
```

或者你可以像这样动态指定多个条目：

```
<% 10.times do |i| %>
task_<%=i%>:
  name: "Task <%= i %>"
<% end %>
```

在第二种情况下，请注意标识符仍然需要位于最左列；你不能按照常规 Ruby 风格建议的方式缩进块内部。

### 6.2 加载 Fixture 数据

Fixture 加载由几个带有默认值的参数控制，这些参数在 test/test_helper.rb 文件中设置。最重要的是 fixtures :all 方法调用，它确保所有 fixture 文件在所有测试中都被加载。过去，主流做法是在每个单独的测试文件中声明需要加载哪些 fixtures。当你的模型交织到足以需要在每个测试文件中加载大量 fixtures 时，这变得很烦人，因此随着时间的推移，始终加载所有 fixtures 变成了默认做法。（大胆猜测，这大约是在添加事务性 fixtures 的同时，以最大限度地降低加载所有这些数据的性能开销。）

3. 换句话说，就是 Rails 1.x。你知道，2006 年。

默认情况下，fixtures 只加载一次，每个测试方法都在数据库事务中进行。在测试方法结束时，事务会被回滚，从而恢复初始 fixture 状态。这大大缩短了测试时间^4，除非你的数据库不支持事务（很可能是因为你使用了带有 MyISAM 表的 MySQL）。

4. 我差点写了“这太酷了”，但决定这不够专业。

如果你实际上正在尝试测试应用程序中的事务性行为，Fixture 事务也是一个问题，在这种情况下，Fixture 事务会淹没你试图测试的事务。如果你需要不那么激进的事务行为，可以进入 `test/test_helper.rb` 文件，将赋值 `self.use_transactional_fixtures = true` 中的值改为 `false`。这将更改所有测试的值，但你也可以通过在单独的类中包含该赋值（设置为 false）来按类覆盖该值。没有办法将此行为更改得足够细粒度，以便仅为单个方法使用非事务性行为。

### 6.3 为什么 Fixtures 令人头疼

Fixtures 在刚开始使用时非常棒，但在复杂项目中长期使用会暴露出问题。以下是一些需要注意的事项。

#### Fixtures 是全局的

默认的 Rails 应用程序中只有一组 fixtures。因此，每当你需要处理边界情况时，都想不断向 fixture 集合中添加新数据点，这种诱惑几乎无法抗拒。问题是，每当你因为需要测试左撇子用户向偶然住在斐济的朋友关系用户发送消息会发生什么，或者你需要的任何其他古怪场景而添加一个用户时，其他每个测试都必须处理该数据点成为测试数据一部分的问题。
