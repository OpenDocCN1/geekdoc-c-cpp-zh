

作为一个事务，以确保所有分数修改作为一个单元成功，或者如果发生错误则全部取消。

## 9.2.1.1 在 PHP 中收集 Web 输入

在实现 score_entry.php 脚本之前，我们必须稍作绕道，讨论 PHP 中输入参数的工作原理。该脚本需要执行几种不同的操作，这意味着它必须在页面之间传递状态值，以便脚本在每次调用时都能知道应该做什么。实现此目的的一种方法是在 URL 末尾传递参数。例如，我们可以像这样将名为 action 的参数添加到脚本 URL 中：

```
http://localhost/gp/score_entry.php?action=value
```

参数值也可能来自用户提交的表单内容。表单中作为表单提交一部分由用户浏览器返回的每个字段都将有一个名称和一个值。

PHP 通过特殊数组将输入参数提供给脚本。作为 get 请求一部分发送的编码在 URL 末尾的参数被放置在 $_GET_VARS 全局数组和 $_GET 超全局数组中。对于在 post 请求中接收到的参数（例如 method 属性值为 post 的表单的内容），参数被放置在 $_POST_VARS 全局数组和 $_POST 超全局数组中。

如果在 PHP 脚本顶层以外的上下文中使用全局数组（例如在函数定义中），则必须显式声明它们。超全局数组可以在任何作用域中访问，无需特殊声明。为简单起见，我们将使用 $_GET 和 $_POST 超全局数组。（无论如何，$_GET_VARS 和 $_HTTP_POST_VARS 已弃用。）

$_GET 和 $_POST 是关联数组，其元素以参数名为键。例如，在 URL 中发送的 action 参数将作为 $_GET["action"] 的值提供给 PHP 脚本。假设表单包含名为 name 和 address 的字段。当用户提交表单时，Web 服务器会调用脚本来处理表单内容。如果表单作为 get 请求提交，脚本可以通过检查 $_GET["name"] 和 $_GET["address"] 变量的值来了解表单中输入了什么值。如果表单作为 post 请求提交，变量将位于 $_POST["name"] 和 $_POST["address"] 中。

对于包含大量字段的表单，为每个字段都赋予唯一名称可能不方便。PHP 使将数组传入和传出表单变得容易。如果使用 x[0]、x[1] 等字段名，PHP 会将它们存储在 $_GET["x"] 或 $_POST["x"] 中，其值本身也是一个数组。如果将数组值赋给变量 $x，则数组元素可作为 $x[0]、$x[1] 等使用。

在大多数情况下，我们不关心参数是通过 get 还是 post 提交的，因此可以编写一个名为 script_param() 的实用程序，它接受参数名并检查两个数组以查找参数值。如果参数不存在，该例程返回 NULL：

```
function script_param ($name) {
    $val = NULL;
    if (isset ($_GET[$name]))
        $val = $_GET[$name];
    else if (isset ($_POST[$name]))
        $val = $_POST[$name];
    if (get_magic_quotes_gpc ())
        $val = remove_backslashes ($val);
    return ($val);
}
```

script_param() 使脚本能够轻松按名称访问输入参数的值，而无需关心它们可能存储在哪个数组中。它还在提取参数值后通过将值传递给 remove_backslashes() 来处理参数值。这样做的目的是适应在 PHP 初始化文件中启用 magic_quotes_gpc 设置的配置，例如：

```
magic_quotes_gpc = on;
```

如果启用了该设置，PHP 会在参数值中添加反斜杠以引用特殊字符（如引号或反斜杠）。额外的反斜杠使得检查参数值是否有效变得更加困难，因此 remove_backslashes() 会将其删除。它使用递归算法实现，因为在 PHP 中可以创建采用嵌套数组形式的参数：

```
function remove_backslashes ($val)
{
    if (is_array ($val))
    {
        foreach ($val as $k => $v)
            $val[$k] = remove_backslashes ($v);
    }
    else if (!is_null ($val))
        $val = stripslashes ($val);
    return ($val);
}
```

## Web 输入参数和 register_globals

您可能熟悉 PHP 的 register_globals 配置设置，该设置会导致 Web 输入参数直接注册到脚本变量中。例如，名为 x 的表单字段或 URL 参数将直接存储在脚本中名为 $x 的变量中。不幸的是，启用此功能意味着客户端可能以您意想不到的方式在脚本中设置变量。这是一个安全风险，因此 PHP 开发团队建议禁用 register_globals。script_param() 例程故意仅使用专门为输入参数提供的数组，这更安全，并且无论 register_globals 设置如何都能工作。

## 9.2.1.2 显示和输入分数

现在我们已经具备了方便提取 Web 输入参数的支持，可以使用该支持来编写 score_entry.php。该脚本需要能够在自身的一次调用与下一次调用之间传递信息。我们将为此使用一个名为 action 的参数，脚本执行时可以按以下方式获取它：

```
$action = script_param ('action');
```

如果未设置该参数，则表示脚本正在第一次被调用。否则，它可以测试 action 的值以确定要做什么。score_entry.php 的一般框架如下：

```
<?php
# score_entry.php - Score Entry script for grade-keeping project

require_once "sampdb_db.php";

# define action constants

define ("SHOW_INITIAL_PAGE", 0);
define ("SOLICIT_EVENT", 1);
define ("ADD_EVENT", 2);
define ("DISPLAY_SCORES", 3);
define ("ENTER_SCORES", 4);

# ... put input-handling functions here ...

$title = "Grade-Keeping Project -- Score Entry";
html_begin ($title, $title);

$dbh = sampdb_connect ();

# determine what action to perform (the default is to
# present the initial page if no action is specified)

$action = script_param ('action');
if (is_null ($action))
    $action = SHOW_INITIAL_PAGE;

switch ($action)
{
case SHOW_INITIAL_PAGE:        # present initial page
    display_events ($dbh);
    break;

case SOLICIT_EVENT:            # ask for new event information
    solicit_event_info ();
    break;

case ADD_EVENT:                # add new event to database
    add_new_event ($dbh);
    display_events ($dbh);
    break;
case DISPLAY_SCORES:    # display scores for selected event
    display_scores ($dbh);
    break;
case ENTER_SCORES:      # enter new or edited scores
    enter_scores ($dbh);
    display_events ($dbh);
    break;
default:
    die ("Unknown action code ($action)\n");
}
$dbh = NULL;    # close connection
html_end ();
?>
```

$action 变量可以采用多个值，我们在 switch 语句中对其进行测试。在 PHP 中，switch 与 C 语言中的对应语句非常相似；这里用它来确定要采取哪个操作并调用实现该操作的函数。为了避免使用字面操作值，switch 语句引用了使用 PHP 的 define() 构造在脚本前面设置的符号操作名称。

让我们逐一检查处理这些操作的函数。第一个是 display_events()，它通过从 MySQL 中检索 grade_event 表的行并显示它们来呈现允许的事件列表。表中的每一行都列出了成绩 ID、日期和事件类别（测试或小测验）。事件 ID 在页面上显示为超链接，您可以选择它来编辑该事件的分数。在事件行之后，该函数会添加一行，其中包含一个链接，用于创建新事件：

```
function display_events ($dbh)
{
    print ('Select an event by clicking on its number, or select\n');
    print ('New Event to create a new grade event:<br /></br>\n');
    print ('<table border="1"><tr>\n');

    # Print a row of table column headers

    print ('<tr>\n');
    display_cell ('th', 'Event ID');
    display_cell ('th', 'Date');
    display_cell ('th', 'Category');
    print ("</tr>\n");

    # Present list of existing events. Associate each event id with a
    # link that will show the scores for the event.
```

