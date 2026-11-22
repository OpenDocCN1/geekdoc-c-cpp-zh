

假设密码匹配，`display_entry()` 会从 `member` 表中查找给定会员 ID 对应的行，然后生成一个用该行值初始化的编辑表单。大多数字段都显示为可编辑的文本字段，以便用户可以更改它们，但有两个例外。首先，`member_id` 值显示为静态文本。这是唯一标识该行的键值，因此不应更改。其次，过期日期不是我们希望联盟成员能够更改的内容。（他们可以将日期推迟到更远的未来，实际上在不支付会费的情况下续期会员资格。）另一方面，如果在登录时提供了管理密码，脚本确实会在可编辑字段中显示过期日期。假设联盟秘书知道这个密码，这使秘书能够为续期会员资格的会员更新过期日期。

The `display_column()` function handles display of field labels and values. Its arguments are the label to display next to the field value, the array that contains the row to be edited, the name of the column within the row that contains the field value, and a boolean value that indicates whether to present the value in editable or static form. The last value is optional, with a default value of `TRUE`:

`display_column()` 函数处理字段标签和值的显示。其参数包括：要在字段值旁显示的标签、包含要编辑行的数组、行中包含字段值的列名，以及一个布尔值，用于指示是以可编辑形式还是静态形式呈现值。最后一个值是可选的，默认值为 `TRUE`：

```php
function display_column ($label, $row, $col_name, $editable = TRUE)
{
    print ("<tr>\n");
    print ("<td>" . htmlspecialchars ($label) . "</td>\n");
    print ("<td>");
    if ($editable) # display as editable field
        text_field ("row[$col_name]", "$row[$col_name]", 80);
    else # display as read-only text
        print (htmlspecialchars ($row[$col_name]));
    print ("</td>\n");
    print ("</tr>\n");
}
```

For editable values, `display_column()` generates text fields using names that have the format `row[_col_name_]`. That way, when the user submits the form, PHP will place all the field values into an array variable, with elements keyed by column name. This makes it easy to extract the form contents and to associate each field value with its corresponding `member` table column when we update the row in the database. For example, by fetching the array into a `$row` variable, we can access the telephone number as `$row["phone"]`. The `display_entry()` function also embeds the `member_id` and password values as hidden fields in the form so that they will carry over to the next invocation of `edit_script.php` when the user submits the edited entry. The ID enables the script to determine which member table row to update, and the password enables it to verify that the user logged in before. (Notice that this simple authentication method involves parsing the password back and forth in clear text, which isn’t generally such a great idea. But the Historical League is not a high-security organization, so this method suffices for our purposes. Were you performing operations such as financial transactions, you'd certainly use a more secure form of authentication.)

对于可编辑值，`display_column()` 使用格式为 `row[_col_name_]` 的名称生成文本字段。这样，当用户提交表单时，PHP 会将所有字段值放入一个数组变量中，元素按列名键入。这样，在更新数据库中的行时，就可以轻松提取表单内容，并将每个字段值与其对应的 `member` 表列关联起来。例如，通过将数组获取到 `$row` 变量中，我们可以将电话号码作为 `$row["phone"]` 访问。`display_entry()` 函数还将 `member_id` 和密码值作为隐藏字段嵌入表单中，以便在用户提交编辑后的条目时，它们会传递到 `edit_script.php` 的下一次调用。ID 使脚本能够确定要更新哪个会员表行，密码使其能够验证用户之前是否登录过。（请注意，这种简单的身份验证方法涉及以明文形式来回解析密码，这通常不是个好主意。但历史联盟不是高安全性组织，因此这种方法足以满足我们的目的。如果您正在执行诸如金融交易之类的操作，您肯定会使用更安全的身份验证形式。）

The function that updates the membership entry when the form is submitted looks like this:

表单提交时更新会员条目的函数如下所示：

```php
function update_entry ($dbh)
{
    # Get script parameters; trim whitespace from the ID, but not
    # from the password, because the password must match exactly,
    # or from the row, because it is an array.

    $member_id = trim (script_param ("member_id"));
    $password = script_param ("password");
    $row = script_param ("row");

    $member_id = trim ($member_id);
    if (empty ($member_id))
        die ("No member ID was specified\n");
    if (!ctype_digit ($member_id))        # must look like integer
        die ("Invalid member ID was specified (must be an integer)\n");
    if (!check_pass ($dbh, $member_id, $password) &&
        !check_pass ($dbh, 0, $password))
        die ("Invalid password\n");
    # Examine the metadata for the member table to determine whether
    # each column allows NULL values. (Make sure nullability is
    # retrieved in uppercase.)
    $stmt = "SELECT COLUMN_NAME, UPPER(IS_NULLABLE)
    FROM INFORMATION_SCHEMA.COLUMNS
    WHERE TABLE_SCHEMA = ? AND TABLE_NAME = ?";
    $sth = $dbh->prepare ($stmt);
    $sth->execute (array ($sampdb, "member"));
    $nullable = array ();
    while ($info = $sth->fetch ())
        $nullable[$info[0]] = ($info[1] == "YES");
    # Iterate through each field in the form, using the values to
    # construct an UPDATE statement that contains placeholders, and
    # the array of data values to bind to the placeholders.
    $stmt = "UPDATE member ";
    $delim = "SET";
    $params = array ();
    foreach ($row as $col_name => $val)
    {
        $stmt .= "$delim $col_name=?";
        $delim = ",";
        # if a form value is empty, update the corresponding column value
        # with NULL if the column is nullable. This prevents trying to
        # put an empty string into the expiration date column when it
        # should be NULL, for example.
        $val = trim ($val);
        if (empty ($val))
        {
            if (!$nullable[$col_name])
                $params[] = NULL; # enter NULL
            else
                $params[] = ""; # enter empty string
        }
        else
            $params[] = $val;
    }
    $stmt .= " WHERE member_id = ?";
    $params[] = $member_id;
    $sth = $dbh->prepare ($stmt);
    $sth->execute ($params);
    print ("<br />\n <a href=\"$self\">Edit another member record</a>\n");
}
```

First we re-verify the password to make sure someone isn’t attempting to hoax us by sending a faked form, and then we update the entry. The update requires some care because if a field in the form is blank, it may need to be entered as NULL rather than as an empty string. The expiration column is an example of this. Suppose that the League secretary logs in with the administrative password (so that the expiration field is editable) and clears the field to indicate “lifetime membership.” This should correspond to a NULL membership expiration date in the database, not an empty string (which isn’t a legal date). Therefore, it’s necessary to be able to tell which columns can take NULL values and insert NULL (rather than an empty string) when such a column is left blank in the form.

首先，我们会重新验证密码，以确保没有人试图通过发送伪造表单来欺骗我们，然后再更新条目。更新需要小心，因为如果表单中的某个字段为空，可能需要将其输入为 NULL 而不是空字符串。过期列就是一个示例。假设联盟秘书使用管理密码登录（因此过期字段是可编辑的），并清除该字段以表示“终身会员资格”。这应对应于数据库中的 NULL 会员过期日期，而不是空字符串（这不是合法日期）。因此，有必要能够判断哪些列可以接受 NULL 值，并在表单中留空此类列时插入 NULL（而不是空字符串）。

To handle this problem, update_entry() looks up the metadata for the member table and constructs an associative array keyed on column name that indicates which columns can have NULL values and which cannot. This information is available in the COLUMNS table of the INFORMATION_SCHEMA database. The values that we need from the table are the column name and whether it allows NULL values (that is, the COLUMN_NAME and IS_NULLABLE values).

为处理此问题，`update_entry()` 会查找会员表的元数据，并构建一个按列名键入的关联数组，指示哪些列可以有 NULL 值，哪些列不能。此信息可在 INFORMATION_SCHEMA 数据库的 COLUMNS 表中找到。我们需要从表中获取的值是列名以及是否允许 NULL 值（即 COLUMN_NAME 和 IS_NULLABLE 值）。

At this point, the edit_member.php script is finished. Install it in the ushl directory of the web document tree, let the members know their passwords, and they’ll be able to update their own membership information over the Web.

此时，edit_member.php 脚本已完成。将其安装在 Web 文档树的 ushl 目录中，让会员知道他们的密码，他们就可以通过 Web 更新自己的会员信息了。

## Introduction to MySQL Administration

## MySQL 管理简介

MySQL has grown in complexity somewhat over time as it has become more capable. But as database systems go, MySQL is relatively simple to use, and the effort required to bring up a MySQL installation and use it is modest as well. This simplicity accounts for much of MySQL’s popularity, especially among people who aren’t, and don’t want to be, system administrators. It helps to be a trained computer professional, but that’s certainly not a requirement for running MySQL successfully.

随着时间的推移，MySQL 在功能上变得更加强大，复杂性也有所增加。但在数据库系统中，MySQL 相对容易使用，搭建 MySQL 安装并使用它所需的精力也较少。这种简单性解释了 MySQL 流行的很大一部分原因，尤其是在那些不是、也不想成为系统管理员的人群中。拥有受过训练的计算机专业人员背景有所帮助，但这当然不是成功运行 MySQL 的必要条件。

Nevertheless, a MySQL installation doesn’t run itself, regardless of your level of expertise. Someone must watch over it to make sure it operates smoothly and efficiently, and someone must know what to do when problems occur. If the job falls on you to make sure MySQL is happy at your site, keep reading.

尽管如此，无论您的专业水平如何，MySQL 安装都不会自行运行。有人必须监督它，以确保其平稳高效地运行，并且有人必须知道在出现问题时该怎么办。如果这项工作落在您身上，需要确保您所在站点的 MySQL 运行良好，请继续阅读。

Part III of this book, “MySQL Administration,” examines the various duties of MySQL administrators. This chapter provides a brief overview of the responsibilities involved in administering a MySQL installation. The following chapters provide detailed instructions for carrying them out.

本书第三部分“MySQL 管理”探讨了 MySQL 管理员的各项职责。本章简要概述了管理 MySQL 安装所涉及的职责。后续章节提供了执行这些任务的详细说明。

If you are a new or inexperienced MySQL administrator, don’t let the long list of responsibilities presented in this chapter scare you. Each task listed in the following sections is important, but you need not learn them all at once. If you like, you can use the chapters in this part of the book as a reference, looking up topics as you discover that you need to know about them.

如果您是新手或经验不足的 MySQL 管理员，不要让本章中列出的长长的职责清单吓到您。后续各节中列出的每项任务都很重要，但您无需一次性全部学会。如果您愿意，可以将本书这一部分的章节用作参考，在发现需要了解相关主题时再去查阅。

If you have experience administering other database systems, you will find that running a MySQL installation is similar in some ways and that your experience is a valuable resource. But MySQL administration also has its own unique requirements. This part of the book will help you become familiar with them.

如果您有管理其他数据库系统的经验，您会发现运行 MySQL 安装在某些方面是相似的，并且您的经验是宝贵的资源。但 MySQL 管理也有其自身独特的要求。本书这一部分将帮助您熟悉这些要求。

