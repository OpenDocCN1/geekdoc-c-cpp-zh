

alert() 以输入字符串变量作为参数，该参数由 "" + input_string + "" 括起来并表示。

- E. 除了系统错误检查之外，我们还需要检查 Web Service 项目基类中定义的成员数据 SQLOK，以确保此数据更新没有应用程序错误。此成员数据返回的 false 值表示此数据更新遇到了某些应用程序错误，并且存储在另一个成员数据 SQLError 中的错误源将使用 JavaScript 函数 alert() 显示。

同样，我们可以为删除按钮的 Click 方法开发代码，以针对我们的示例数据库执行数据删除操作。

### 9.7.3.3 为删除按钮的 Click 方法开发代码

此方法的功能是：当从客户端页面窗口的列表框控件或 Course ID 文本框控件中选择了某个 course_id 时，主键等于该 course_id 的选定课程将从我们的示例关系数据库的所有表中删除，包括子表和父表。

双击客户端页面窗口中的删除按钮以打开删除 Click 方法，并将图 9.97 所示的代码输入此方法。

让我们仔细看看这段代码，了解它的工作原理。

- A. 创建了我们 Web 代理类 wsSQLDelete 的一个新实例，并使用该实例访问我们在 Web Service 类 WebServiceSQLUpdateDelete 中开发的 Web 方法 SQLDelete(SP)，以在我们的示例数据库中执行数据删除操作。

- B. 还创建了一个局部字符串变量 errMsg，用于保留稍后将作为错误消息一部分显示的错误源。

- C. 使用 try...catch 块调用 Web 方法 SQLDeleteSP()，传入一段课程信息 course_id，它作为标识符运行存储过程 WebDeleteCourse(SP)，以在我们的示例数据库中执行此课程删除操作。

![](img/11be9e4dde15044cb2e8250d8afd8922_859_0.png)

图 9.97 删除按钮 Click 方法的代码。

- D. 如果在该数据删除操作过程中遇到任何错误，将显示一条错误消息。请注意此错误消息的显示格式。要在客户端的消息框中显示字符串变量，必须使用 JavaScript 函数 alert()，并将输入字符串变量作为参数，该参数由 "" + input_string + "" 括起来并表示。

- E. 除了系统错误检查之外，我们还需要检查 Web Service 项目基类中定义的成员数据 SQLOK，以确保此数据删除没有应用程序错误。此成员数据返回的 false 值表示此数据删除遇到了某些应用程序错误，并且存储在另一个成员数据 SQLError 中的错误源将被显示。

转到 File|Save All 菜单项以保存这些修改和开发。接下来，让我们对选择按钮的 Click 方法进行代码修改。

### 9.7.3.4 修改选择按钮的 Click 方法及相关方法中的代码

此方法的功能是：在执行数据更新或删除操作后，我们需要通过从示例数据库中检索选定教师教授的相关课程来确认此操作。为此，用户应从 Faculty Name 组合框控件中选择所需教师，并单击选择按钮。然后，此方法将调用我们在 Web Service 项目中开发的 Web 方法 GetSQLCourse()，并从该 Web 方法返回一个包含所选教师教授的所有检索到的课程的实例。将执行一些用户定义的方法，以从返回的实例中提取这些课程，并在我们的客户端页面窗口的列表框控件中显示它们。打开此方法，并对此方法执行图 9.98 所示的修改：让我们仔细看看这段代码，了解它的工作原理。

- A. 将新实例的名称重命名为 wsSQLSelect，并将 Web 代理类的名称更改为 WS_SQLUpdateDelete.WebServiceSQLUpdateDelete。

- B. 添加一个更多的局部字符串变量 errMsg，稍后将用于存储错误源。由于此应用程序中只使用一种方法（存储过程方法），因此删除用于方法检查过程的 if...else...end if 块。此外，删除 else 和 end if 半块之间的所有代码，因为此项目中不使用 DataSet 方法。

- C. 将我们 Web 代理类的实例名称从 wsSQLInsert 更改为 wsSQLSelect，并将 Web 方法的名称从 GetSQLInsert() 更改为 GetSQLCourse()。

- D. 将成员数据的名称从 SQLInsertOK 更改为 SQLOK。

- E. 将另一个成员数据的名称从 SQLInsertError 更改为 SQLError。

- F. 删除最后两个方法 FillCourseDataSet() 和 Application["dsFlag"] = false，因为此应用程序不需要这两个操作。

所有修改部分都已以粗体突出显示。

与此选择按钮的 Click 方法相关的两个用户定义方法是 ProcessObject() 和 FillCourseListBox()。对这两个方法的修改包括以下步骤：

- A. 将传递参数 wsResult 的数据类型从 WS_SQLInsert.SQLInsertBase 更改为 WS_SQLUpdateDelete.SQLBase。

- B. 将 if 块的条件变量从 SQLInsertOK 更改为 SQLOK。

- C. 将错误消息成员数据从 SQLInsertError 更改为 SQLError。

- D. 将传递参数 wsResult 的数据类型从 WS_SQLInsert.SQLInsertBase 更改为 WS_SQLUpdateDelete.SQLBase。

图 9.99 显示了两个修改后的方法，修改部分已以粗体突出显示。

转到 File/Save All 菜单项以保存这些修改。接下来，我们将对最后一个方法 SelectedIndexChanged 进行修改，它是页面窗口中课程列表框控件 CourseList 的事件方法。

![](img/11be9e4dde15044cb2e8250d8afd8922_861_0.png)

图 9.99 修改后的方法 ProcessObject 和 FillCourseListBox。

### 9.7.3.5 修改 SelectedIndexChanged 方法中的代码

打开列表框控件 CourseList 的 SelectedIndexChanged 方法，并对此方法执行图 9.100 所示的修改。让我们仔细看看这些修改。

- A. 将新实例的名称重命名为 wsSQLSelect，并将 Web 代理类的名称更改为 WS_SQLUpdateDelete.WebServiceSQLUpdateDelete。

- B. 将我们 Web 代理类的实例名称从 wsSQLInsert 更改为 wsSQLSelect，并将 Web 方法的名称从 GetSQLInsert 更改为 GetSQLCourseDetail。

- C. 将成员数据的名称从 SQLInsertOK 更改为 SQLOK。

- D. 将成员数据的名称从 SQLInsertError 更改为 SQLError。

对相关用户定义方法 FillCourseDetail() 的修改是将传递参数的数据类型从 WS_SQLInsert.SQLInsertBase 更改为 WS_SQLUpdateDelete.SQLBase。

至此，我们已完成对基于 Web 的客户端项目的所有修改，现在是时候运行此项目以访问我们的 Web Service 并执行数据更新和删除操作。但是，在运行此项目之前，请确保我们的 Web Service 项目 WebServiceSQLUpdateDelete 处于打开状态。这可以通过屏幕底部状态栏中的一个小白色图标来识别。如果找不到此类图标，请打开我们的 Web Service 项目 WebServiceSQLUpdateDelete 并单击“开始调试”按钮来运行它。只要我们的 Web Service 运行过一次，就可以单击“关闭”按钮将其终止，但小白色图标应该仍然存在，这意味着我们的 Web Service 已打开并准备好被访问。

现在单击 Build|Build Web Site 菜单项来生成我们的项目。您可能会遇到一些编译错误：一个是 txtCourseId_TextChanged 定义，另一个是 cmdInsert_Click 定义。这两个错误都位于 Course.aspx 页面，因为我们已删除这两个方法。打开该页面并从 Course.aspx 页面中删除这些定义。重新生成项目，然后单击客户端项目中的“开始调试”按钮来运行它。首先，让我们通过

![](img/11be9e4dde15044cb2e8250d8afd8922_862_0.png)

图 9.100 SelectedIndexChanged 方法的修改后代码。

