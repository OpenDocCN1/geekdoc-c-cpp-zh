

事务。这样，更改要么全部一起成功，要么对数据库不做任何更改。PDO 中的事务处理具有以下一般结构（假设已为 PDO 错误启用异常）：

```
try
{
    $dbh->beginTransaction ();    # start the transaction
    # ... perform database operation ...
    $dbh->commit ();              # transaction succeeded
}
catch (PDOException $e)
{
    $dbh->rollback ();            # transaction failed
}
```

score_entry.php 使用该结构来确保数据录入操作的完整性。（回滚操作放在其自己的 try/catch 结构中，以防止回滚失败时终止脚本。）

enter_scores() 函数处理表单内容，以确定需要更新或删除哪些分数：

```
function enter_scores ($dbh)
{
    # Get event ID number and array of scores for the event:
    $event_id = script_param ('event_id');
    $score = script_param ('score');
    if (!ctype_digit ($event_id)) # must look like integer
        die ("Bad event ID\n");
    # Prepare the statements that are executed repeatedly
    $sth_del = $dbh->prepare ('DELETE FROM score
        WHERE event_id = ? AND student_id = ?');
    $sth_repl = $dbh->prepare ('REPLACE INTO score
        (event_id,student_id,score)
        VALUES(?,?,?)');
    # enter scores within a transaction
    try
    {
        $dbh->beginTransaction ();
        $blank_count = 0;
        $nonblank_count = 0;
        foreach ($score as $student_id => $new_score)
        {
            $new_score = trim ($new_score);
            if (empty ($new_score))
            {
                # if no score is provided for student in the form, delete any
                # score the student may have had in the database previously
                ++$blank_count;
                $sth = $sth_del;
                $params = array ($event_id, $student_id);
            }
            else if (ctype_digit ($new_score)) # must look like integer
            {
                # if a score is provided, replace any score that
                # might already be present in the database
                ++$nonblank_count;
                $sth = $sth_repl;
                $params = array ($event_id, $student_id, $new_score);
            }
            else
            {
                throw new PDOException ('invalid score: $new_score');
            }
            $sth->execute ($params);
        }
        # transaction succeeded, commit it
        $dbh->commit ();
        printf ("Number of scores entered: %d<br />\n", $nonblank_count);
        printf ("Number of scores missing: %d<br />\n", $blank_count);
    }
    catch (PDOException $e)
    {
        printf ("Score entry failed: %s<br />\n",
            htmlspecialchars ($e->getMessage ()));
        # roll back, but use empty exception handler to catch rollback failure
        try
        {
            $dbh->rollback ();
        }
        catch (PDOException $e) { }
    }
    print ('<br />\n');
}
```

通过遍历 $score 数组获取学生 ID 值及其关联的分数。循环按如下方式处理每个分数：

- 如果在修剪两端空白后分数为空白，则无需录入。但万一之前有分数，脚本会尝试将其删除。（也许我们之前错误地为实际上缺席的学生输入了分数，现在需要将其删除。）如果学生没有分数，DELETE 找不到可删除的行，但这无害。

- 如果分数不为空，函数会对值进行一些基本验证，如果它看起来像整数则接受。请注意，整数测试是使用模式匹配而不是 PHP 的 `is_int()` 函数完成的。后者用于测试变量的类型是否为整数，但表单值被编码为字符串，`is_int()` 对任何字符串都返回 FALSE，即使它只包含数字字符。我们在这里需要的是内容检查来验证字符串。如果字符串 `$str` 从开头到结尾的每个字符都是数字，则以下函数返回 TRUE：`ctype_digit ($str)`

如果分数看起来没问题，我们将其添加到分数表中。该语句是 REPLACE 而不是 INSERT，因为我们可能正在替换现有分数，而不是录入新分数。如果学生在该成绩事件中没有分数，REPLACE 会添加一行新记录，就像 INSERT 一样。否则，REPLACE 会用新分数替换旧分数。

在循环之前，脚本调用 `beginTransaction()`，它禁用自动提交模式。循环之后，如果没有发生错误，脚本会提交事务。如果出了问题，脚本会回滚事务。

这就完成了 `score_entry.php` 脚本。现在可以通过 Web 浏览器完成所有分数录入和编辑。一个明显的缺点是该脚本不提供安全性；任何能够连接到 Web 服务器的人都可以编辑分数。我们稍后为历史联盟成员录入编辑编写的脚本展示了一种简单的身份验证方案，可以改编用于此脚本。

## 9.2.2 创建交互式在线测验

历史联盟网站的目标之一是提供在线测验版本，类似于联盟在其通讯《美国过去编年史》的儿童版块中发布的一些测验。事实上，我们创建 `president` 表正是为了将其用作基于历史的测验问题的来源。现在让我们使用名为 `pres_quiz.php` 的脚本来实现这一点。

基本思路是随机挑选并提出关于总统的问题，然后征求用户的答案并检查答案是否正确。脚本可能提出的问题类型可以基于 `president` 表行的任何部分，但为了简单起见，我们将其限制为仅询问总统出生地。另一个简化措施是以多选题形式呈现问题。这对用户更容易，用户只需从一组选项中选择，而不是输入响应。这对我们也更容易，因为我们不需要对用户可能输入的任何内容进行模式匹配来检查。我们只需将用户的选择与我们要查找的值进行简单比较即可。

`pres_quiz.php` 脚本必须执行两个功能：

- 最初调用时，它应通过查询 `president` 表中的信息来生成并显示一个新问题。
- 如果用户刚刚提交了响应，脚本必须检查它并提供反馈，以指示是否正确。如果响应不正确，脚本应重新显示同一个问题。否则，它应生成并显示一个新问题。

脚本的大纲非常简单。如果用户没有提交响应，它会呈现初始问题页面；否则，它会检查答案：

```
<?php
# pres_quiz.php - script to quiz user on presidential birthplaces

require_once "sampdb_pdo.php";

# ... put quiz-handling functions here ...

$title = "U.S. President Quiz";
html_begin ($title, $title);

$dbh = sampdb_connect ();

$response = script_param ("response");
if (is_null ($response)) # invoked for first time
    present_question ($dbh); # user submitted response to form
else
    check_response ($dbh);

$dbh = NULL; # close connection

html_end ();
?>
```

要创建问题，我们将使用 ORDER BY RAND()。使用 RAND() 函数，我们可以从 president 表中随机选择行。例如，要随机挑选总统姓名和出生地，此查询即可完成任务：

```
SELECT CONCAT(first_name, ' ', last_name) AS name,
CONCAT(city, ', ', state) AS place
FROM president ORDER BY RAND() LIMIT 1;
```

姓名是我们询问问题的总统，出生地是问题的正确答案。“这位总统出生在哪里？”我们还需要呈现一些错误选项，可以使用类似的查询来选择：

```
SELECT DISTINCT CONCAT(city, ', ', state) AS place
FROM president ORDER BY RAND();
```

从该查询的结果中，我们将选择前四个与正确答案不同的值。在此查询中使用 DISTINCT 的原因是避免为选项列表多次选择同一出生地的可能性。DISTINCT 将会

