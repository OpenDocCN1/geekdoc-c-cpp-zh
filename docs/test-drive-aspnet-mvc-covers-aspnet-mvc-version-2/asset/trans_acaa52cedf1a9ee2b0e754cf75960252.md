

## 将图片上传到我们的想法中

在创建页面中，我们将添加一个字段来上传图片，以便日后查看。在修改 /View/Thought/Create.aspx 之前，我们将扩展 ThoughtController 中 Create(Thought thought) 方法的测试。在更改之前，我们应该先回顾旧测试当前的功能：

```
Download controllers/ThoughtControllerTest.cs

[Test]
public void Should_Add_A_Thought_On_Create()
{
    Thought newThought = new Thought
    {
        Id = 3,
        Name = "Research big screen TVs",
        Topic = Topic.Topics.Find(topic => topic.Name == "Home"),
    };

    var result = (RedirectToRouteResult)
    new ThoughtController().Create(newThought);

    Assert.Contains(newThought, Thought.Thoughts);
    Assert.AreEqual("Index", result.RouteValues["Action"]);
}
```

该测试将一个 Thought 添加到 ThoughtController，确保它被添加到集合 Thought.Thoughts 中，并重定向到 Index() 操作。

现在我们将引入比之前更多的 Rhino Mocks 用法。由于上传的文件通过 HttpContext.Request.Files 访问，我们需要对 TestControllerBuilder 无法处理的文件进行存根。当我们添加新文件并将其存储在目录中（在即将展示的示例中是 UserContent 目录）时，需要确保文件名唯一。一种简单的方法是随机生成一个数字并添加到文件名前面；例如，picture.jpg 变为 12345-picture.jpg。因此，修改后的测试如下所示：

```
Download controllers/ThoughtControllerTest.cs

[Test]
public void Should_Add_A_Thought_And_Upload_An_Image_On_Create()
{
    Thought newThought = new Thought
    {
        Id = 3,
        Name = "Research big screen TVs",
        Topic = Topic.Topics.Find(topic => topic.Name == "Home"),
    };
    MockRepository mocks = new MockRepository();
    var file = mocks.Stub<HttpPostedFileBase>();
    Expect.Call(file.FileName).Return("bigscreen.jpg");
    Expect.Call(file.ContentLength).Return(12);
    mocks.Replay(file);
    var thoughtController = new ThoughtController();
    var builder = new TestControllerBuilder();
    builder.InitializeController(thoughtController);
    builder.Files["ImageAttachment"] = file;
    thoughtController.Create(newThought).
    AssertActionRedirect().ToAction("Index");
    Assert.Contains(newThought, Thought.Thoughts);
    Assert.IsTrue(newThought.
    ImageAttachment.Contains("UserContent/"));
    Assert.IsTrue(newThought.
    ImageAttachment.Contains("~bigscreen.jpg"));
}
```

在第 11 行，我们引入了 Rhino Mocks 的 MockRepository。该类生成新的存根或模拟对象。由于 Request.Files 的接口是只读的，我们从 MockRepository 创建一个存根，用于模拟对 HttpPostedFile 的调用，即我们假装上传的文件。

我们需要接收回一个文件名，因此在第 13 行，我们使用 Rhino Mocks 的 Expect() 方法将属性 FileName 存根为返回 bigscreen.jpg。为了完成存根，我们使用 HttpPostedFile 调用 Replay(object obj)。Replay(object obj) 告诉 Rhino 执行最后一条 Expect() 语句中包含的命令。

配置好存根 HttpPostedFile 后，我们在第 20 行使用 TestControllerBuilder 调用实际附件。这意味着我们期望在上传文件的页面上有一个名为 ImageAttachment 的 input 标签。为了测试添加到文件名中的随机数字，我们在第 28 行需要进行两次单独的 AreEquals() 调用。测试随机数字的另一种方法是通过我们可以存根的提供程序注入行为，但在这种情况下，这种简单的权宜之计已经足够了。

测试现在失败了。让我们使其通过：

```
[AcceptVerbs(HttpVerbs.Post)]
public ActionResult Create(Thought newThought)
{
    newThought.Topic =
    Topic.Topics.
    Find(topic => topic.Id == newThought.Topic.Id);

    HttpPostedFileBase file = Request.Files["ImageAttachment"];
    if (file.ContentLength != 0)
    {
        int randomNumber =
            new Random().Next(100000, Int32.MaxValue);
        string imgUrl =
            "UserContent/" + randomNumber
            + "." + file.FileName;
        file.SaveAs(
            Server.MapPath("~/UserContent/") + "/" +
            randomNumber + "." + file.FileName);
        newThought.ImageAttachment = imgUrl;
    }

    Thought.Thoughts.Add(newThought);
    return RedirectToAction("Index");
}
```

在第 8 行，我们从 Request.Files 中提取文件，并确保有人实际附加了文件，然后再准备将其保存到 Web 服务器。Random 类在第 13 行将一个六到十位的数字添加到我们保存的文件名中。这有助于防止名称冲突，但为了保险起见，我们可能在第 19 行实际保存文件并将其附加回 Thought 之前先执行 File.Exists。

一旦将 ImageAttachment 添加到 Thought，测试就会通过。我们可以看看如何将其与我们的 /View/Thought/Create.aspx 连接起来：

```
Download controller/Thought/Create.aspx

<form action="Create" method="post" enctype="multipart/form-data">
<fieldset>
<legend>Fields</legend>
<p>
<label for="Id">Id:</label>
<%= Html.TextBox("Id") %>
<%= Html.ValidationMessage("Id", "*") %>
</p>

<p>
<label for="Name">Name:</label>
<%= Html.TextBox("Name") %>
<%= Html.ValidationMessage("Name", "*") %>
</p>

<p>
<label for="Topic">Topic:</label>
<%= Html.DropDownList("Topic.Id",
    (List<SelectListItem>) ViewData["Topics"]) %>
</p>
```

![](img/320cd084e0bdaf97366e27906718bb67_111_0.png)

图 5.6：添加类型为 File 的 input 标签会添加用于附加文件的浏览选项。

```
<p>
Attachment: <input type="file" name="ImageAttachment" />
</p>
<p>
<input type="submit" value="Create" />
</p>
</fieldset>
</form>
```

向网站上传文件涉及修改页面的 HTML 以接受 multipart 表单数据。这意味着我们需要移除 HTML 的 BeginForm()，改为编写自己的表单，使其编码 enctype 为 multipart/form-data。我们还必须添加名为 ImageAttachment 且类型为 file 的输入字段，以便与控制器端查找的字符串匹配。我们可以在图 5.6 中看到代码的实际效果。接下来，我们将下载并查看我们的图片。

## 使用 FilePathResult 进行下载

保存或显示文件内容与上传文件同样重要。GetOrganized 需要能够在查看 Thought 时显示附加的图片或下载它们。既然上传功能现已可用，我们现在可以继续实现下载功能。

我们希望为名为 Download(int id) 的新操作编写一个测试，该操作将返回 FilePathResult。我们的测试如下所示：

```
[Test]
public void Should_Download_File_With_Random_Number_Removed_From_Name()
{
    var expectedThought = Thought.Thoughts.First();
    expectedThought.ImageAttachment =
        "UserContent/232923-picture.jpg";

    var fileresult = new ThoughtController().
        Download(expectedThought.Id);
    AssertResults<FilePathResult>();

    //actual filename on web server
    Assert.AreEqual("UserContent/232923-picture.jpg",
        fileresult.FileName);

    //file name that user downloads
    Assert.AreEqual("picture.jpg", fileresult.FileDownloadName);
}
```

此测试的关键在于，我们使用另一个 MVCContrib 方法 AssertResults<FilePathResult>() 来验证我们正在向输出返回一个文件。我们将断言的另外两个字段是 FileName，它表示 Web 服务器上的文件本身，以及 FileDownloadName，即保存在用户计算机上的文件名。在此测试中，我们希望确保随机数字被排除在下载名称之外，因为它们对用户来说毫无意义。

让我们继续使测试通过：

```
// GET: /Thought/Download/5
public FilePathResult Download(int id)
{
    Thought thought = Thought.Thoughts.Find(x => x.Id == id);

    return File("~/" +
        thought.ImageAttachment, "application/octet-stream",
        thought.GetFileName(thought.ImageAttachment)
        .Split(new[] { '~' }, 2)[1];
}
```

