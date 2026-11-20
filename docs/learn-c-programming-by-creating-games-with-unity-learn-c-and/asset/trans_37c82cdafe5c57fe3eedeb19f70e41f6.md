

在条件满足时冻结一个函数，并再次将其聚焦（同一时间只有一个协程在运行）。协程通常被称为并发，因为它们会相互传递控制权。

然后我们声明一个WWW类型的对象，用于运行使用先前定义的url变量的PHP脚本。
我们使用yield命令等待（或“冻结”此函数），直到服务器返回数据。
当数据已接收，它将作为文本保存，使用变量www.text并在Console窗口中打印。

完成此操作后，您可以确保MAMP服务器正在运行，将脚本添加到对象accessDB（即，拖放场景，并检查Console窗口，其应如下图所示）。

![](img/fb68fc7f519114935722abdf18d4401f_375_0.png)

图10-39：从服务器接收数据（通过PHP）

如果您看到此消息，则表示您已成功连接到数据库并从Unity读取其内容。做得好！

现在，虽然我们已成功收集此信息，可以尝试将其显示在文本字段中；这意味着我们需要创建一个字段，将此确认写入其中，还要格式化我们的文本，因为目前从PHP脚本收集的文本可能不易读。

请打开您先前创建的PHP脚本。
按如下修改。
更改代码...

```
echo "Name:".$name;
echo "Score:".$score;
```

改为...

```
echo $name."\t";
echo $score."\n";
```

在先前的代码中：
我们通过添加字符"\t"（即制表符）修改了显示名称的代码行。
我们通过添加字符"\n"（即换行符）修改了显示分数的代码行。

完成此更改后，我们可以保存PHP脚本并专注于我们的C#脚本。

- 请保存PHP脚本。
- 切换回Unity。
- 创建一个新的Text UI对象 | UI |
- 重命名它
- 更改其高度为
- 使用Move工具将其移动到屏幕中心（您可以暂时切换到2D模式，然后在Hierarchy窗口中单击此对象）。
- 使用...您可以清空其文本字段。

![](img/fb68fc7f519114935722abdf18d4401f_377_0.png)

图10-40：清空文本字段

按如下修改C#脚本。

在类的开头添加以下代码。

```
using UnityEngine.UI;
```

按如下修改Start函数中的代码（新代码为粗体）。

```
IEnumerator Start()
{
WWW www = new WWW(url);
yield return www;
string result = www.text;
print("data received"+result);
GameObject.Find ("high_scores").GetComponent<Text>().text = result;
}
```

请保存C#脚本，运行场景，并检查玩家的名称（及其分数）是否显示在您创建的文本字段中。

既然我们知道我们的PHP脚本有效，并且可以通过Unity访问数据库，我们将修改代码，以便可以获取两种类型的信息：（1）用户是否实际存在于数据库中，以及（2）该玩家的分数（如果已存在于数据库中）。

## 更新玩家记录

在本节中，我们将创建一个简单的界面，用于捕获玩家的名称或昵称。一旦捕获此信息，我们将访问数据库并检查用户是否存在。如果是这种情况，我们将只更新数据库，否则，我们将创建一个带有相应分数的新用户。就本示例而言，分数将暂时硬编码。

让我们先从创建界面开始。

如果您愿意，现在可以使用Scene视图左上角的2D按钮切换到2D模式。

请创建一个新的Input Field | UI | Input

这应该在Canvas对象中创建一个名为Input Field的对象；在此对象中，您还将看到两个名为Placeholder和...的对象，如下图所示。

![](img/fb68fc7f519114935722abdf18d4401f_378_0.png)

图10-41：创建InputField对象

运行您的场景：您应该能够看到如下图所示的输入字段。

![](img/fb68fc7f519114935722abdf18d4401f_379_0.png)

图10-42：测试Input Field对象

此时我们可以在此字段中输入文本；但是，我们需要找到一种方法，在用户按下“Enter”键或我们选择的另一个键或按钮时存储此信息。

因此，为了能够检查用户是否已验证其输入（例如，按下“Enter”键），我们将创建一个检测此情况发生时的脚本；该脚本将随后存储在文本输入字段中输入的值。

请创建一个新的C#脚本。

将此脚本命名为SaveScore（或任何您选择的其他名称）。将此脚本添加到对象。打开此脚本进行编辑。

在脚本顶部添加以下代码，以便我们可以轻松引用UI对象：

```
using UnityEngine.UI;
```

请在Start函数中添加以下代码：

```
gameObject.GetComponent<InputField>().onEndEdit.AddListener(saveScore);
```

在先前的代码中，我们执行以下操作：

我们访问与此脚本链接的对象的InputField组件（即，

然后我们使用该事件，这意味着我们将跟踪用户何时完成了文本编辑。

当这种情况发生时，我们将调用名为saveScore的函数（我们尚未创建）。

因此，总结一下，我们为事件onEndEdit创建一个事件监听器，该监听器将链接到该函数。因此，此函数将“处理”该事件。

最后，我们只需创建此函数：

请在类中添加以下代码（例如，在Update函数之后）。

```
void saveScore(string textInField)
{
print ("Starting to save score for user "+textInField);
}
```

请保存您的代码。

您现在可以通过以下方式测试场景：

- 运行场景。
- 在文本字段中输入文本。
- 按键盘上的“Enter”键。
- 查看Inspector，看文本是否显示在那里。

如果这有效，我们知道我们可以在输入字段中输入文本（并从中收集文本）；我们只需要能够将此文本发送到将检查该用户是否存在的PHP脚本。

请复制文件updateScore并将副本重命名为updateScore_b（请将副本文件保存在与原始PHP文件相同的文件夹中）。打开此文件（即，注释或删除以下代码）。

```
/*$query = "SELECT * FROM high_scores";
$result= mysqli_query($con, $query);
$n = mysqli_num_rows($result);
for ($i = 0; $i < $n; $i++)
{
$name = mysqli_fetch_assoc($result)["name"];
$score = mysqli_fetch_assoc($result)["score"];
echo $name."\t";

echo $score."\n";
}*/
```

改为在脚本末尾添加以下代码（新代码为粗体）：

```
mysqli_select_db($con, $database) or die("Unable to connect to database");
$name = $_GET["name"];
echo "name: ".$name;
```

在先前的代码中：

如前几节所示，函数$_GET['name']将获取（或获得）名为name的变量的值，该变量作为URL的一部分在调用PHP页面时传递。
然后将此变量显示在屏幕上。

我们现在可以检查我们的代码：

保存PHP代码并打开浏览器。
确保MAMP/WAMP正在运行，并且服务器（即，Apache和MySQL）处于活动状态。

![](img/fb68fc7f519114935722abdf18d4401f_382_0.png)

图10-43：检查服务器是否处于活动状态

打开URL

页面应显示以下文本：

name: myname

此时我们知道我们可以成功传递一个变量（即，到PHP页面）。

现在，下一步是针对这个特定名称查询数据库。换句话说，我们将尝试访问与我们先前存储的名称对应的用户的记录/行。

请将以下代码添加到PHP脚本中：

```
$query = "SELECT * FROM high_scores WHERE name = '$name'";

$result= mysqli_query($con, $query);
$n = mysqli_num_rows($result);
if ($n > 0) echo "Found 1 record"; else echo "Sorry not registered";
```

在先前的代码中：

我们创建一个查询语句。
对于此查询，我们从名为...的表中选择所有记录，然后专注于名称与变量$name中存储的名称相匹配的记录（如果您记得，该值作为URL的一部分传递）。 :-)

我们现在可以测试代码：

请保存您的代码。

在浏览器中打开此URL：

http://localhost:8888/updateScore_b.php?name=test

页面应显示：

name: Sorry not registered

显示“Sorry not registered”是因为我们故意犯了一个错误，要求服务器显示一个不存在的记录（即，数据库和表中当前可用的记录都没有名为“test”的名称）。

