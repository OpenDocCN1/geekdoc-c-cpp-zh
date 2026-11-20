

## 检查错误

与处理用户输入时类似，你无法控制用户在程序读取的文件中保存了什么。有时，由于人为错误，文件中的数据可能不正确。很多事情都可能出错（稍后你将看到），你的程序需要准备好处理这些错误。

幸运的是，Small Basic 始终做好了准备！当你调用 WriteContents() 时，该方法会根据操作是否成功自动返回 "SUCCESS" 或 "FAILED"。编写良好的程序会检查返回的字符串，并在失败时采取行动。让我们更新清单 19-2 以检查 WriteContents() 的返回值。用清单 19-3 中的以下代码替换第 17 行的语句：

```
result = File.WriteContents(outFile, strOut) ' Writes strOut to file
If (result = "SUCCESS") Then
    TextWindow.WriteLine("Output saved to: " + outFile)
Else
    TextWindow.WriteLine("Failed to write to: " + outFile)
    TextWindow.WriteLine(File.LastError)
EndIf
```

清单 19-3：检查 WriteContents() 的返回值

首先，我们将 WriteContents() 的返回值保存在名为 result 的变量中（第 16 行），然后检查该方法的返回值。如果该方法成功（第 17 行），我们会通知用户输出已成功保存（第 18 行）。如果操作失败（第 19 行），我们会告诉用户程序未能写入输出文件（第 20 行），然后使用 File 对象的 LastError 属性显示失败原因（第 21 行）。如果写入文件失败，WriteContents() 会自动更新此属性。

编写处理失败情况的代码后，我们需要通过故意使其失败来测试代码。以下是几种可能导致 WriteContents() 失败的错误：

- 1. 输出文件的路径不存在。
- 2. 输出文件已在另一个程序中打开。
- 3. 没有足够的空间来保存文件。

让我们尝试第一种可能性，看看会发生什么。

### 路径不存在

输入清单 19-4 中的简短程序。

```
' BadPath.sb
path = "C:\Temp\Folder1\Out.txt"
res = File.WriteContents(path, "Hello")
TextWindow.WriteLine(res + " : " + File.LastError)
```

清单 19-4：路径不存在时写入文件失败

此程序的输出如下：

```
FAILED: Could not find a part of the path 'C:\Temp\Folder1\Out.txt'.
```

该程序尝试将字符串 "Hello" 写入输出文件（第 2–3 行）。目录 Temp 存在，但子目录 Folder1 不存在（就像圣诞老人一样），因此 WriteContents() 失败。

## 追加到文件

WriteContents() 方法会覆盖现有文件，但 AppendContents() 方法会打开指定文件并将数据添加到文件末尾，而不会擦除其原始内容。

与 WriteContents() 类似，AppendContents() 接受两个参数：输出文件的路径名和要追加到文件末尾的字符串。如果操作成功，该方法返回 "SUCCESS"；否则，它返回 "FAILED"。如果传递给 AppendContents() 的文件不存在，则会为你创建该文件，并将字符串写入其中。如果文件已存在，字符串将追加到其末尾。

要了解 AppendContents() 方法的用法，假设你需要维护一个日志文件，用于记录程序中的操作、错误和其他事件。为了保持程序简单，我们只记录程序执行的时间。每次运行程序时，你都会向日志文件添加一条包含日期和时间的记录。完整程序在清单 19-5 中：

清单 19-5：演示 AppendContents() 方法

```
1 ' AppendContentsDemo.sb
2 outFile = Program.Directory + "\Log.txt"
3
4 strlog = Clock.WeekDay + ", " + Clock.Date + ", " + Clock.Time
5 result = File.AppendContents(outFile, strlog)
6 If (result = "FAILED") Then
7    TextWindow.WriteLine("Failed to write to: " + outFile)
8    TextWindow.WriteLine("Failed to write to: " + outFile)
9 EndIf
10
11 TextWindow.WriteLine("Thank you for using this program. And for using deodorant.")
```

运行此程序时，它会创建一个包含当前星期、日期和时间的日志字符串（第 4 行），并将此字符串追加到程序目录中名为 Log.txt 的日志文件末尾（第 5 行）。如果写入文件失败，程序会显示一条解释失败原因的错误消息（第 7–8 行）。然后程序显示一条消息（第 11 行）并结束。

每次运行此程序时，都会向 Log.txt 文件末尾追加一行新内容。以下是运行程序三次后 Log.txt 的输出：

```
Sunday, 7/19/2015, 12:40:39 PM
Sunday, 7/19/2015, 12:43:21 PM
Sunday, 7/19/2015, 12:47:25 PM
```

## ReadLine、WriteLine 和 InsertLine

ReadContents() 和 WriteContents() 方法允许你一次性读取和写入文件的全部内容。有时这正是你需要的。但在其他情况下，一次读取或写入一行可能更好。

File 对象提供 ReadLine() 方法，用于从文件中读取单行文本。一行文本由以回车和换行符对结尾的字符串组成。ReadLine() 读取该行上的所有文本，直到（但不包括）回车字符。此方法接受两个参数：文件的路径和要读取的文本的行号。文件的第一行是行号 1，第二行是 2，依此类推。如果文件包含指定的行号，该方法返回该行的文本。否则，它返回空字符串。

File 对象还提供 WriteLine() 方法，用于将一行文本输出到文件。此方法接受三个参数：文件的路径、要写入文本的行号以及要写入的文本。使用此方法时，请记住以下信息：

- 1. 如果文件不存在，WriteLine() 会创建它。
- 2. 如果文件包含指定的行号，WriteLine() 会覆盖该行。
- 3. 如果指定的行号大于文件中的行数，则指定的文本将追加到文件末尾。例如，如果文件包含三行，并且你要求 WriteLine() 在第 100 行写入新文本，则指定的文本将写在第 4 行。
- 4. WriteLine() 会自动在传递的文本末尾写入回车和换行符。这意味着你不需要手动将这些字符追加到字符串中。
- 5. 如果操作成功，WriteLine() 返回 "SUCCESS"；否则，它返回 "FAILED"。

除了 ReadLine() 和 WriteLine() 之外，File 对象还提供 InsertLine() 方法，用于在文件的指定行号处插入一行文本。与 WriteLine() 方法类似，此方法接受三个参数：文件的路径、要插入新文本的行号以及要插入的文本。InsertLine() 不会覆盖指定行处的任何现有内容。如果操作成功，InsertLine() 返回 "SUCCESS"；否则，它返回 "FAILED"。

例如，让我们编写一个简单的程序，根据用户的名和姓创建登录名。该程序将读取一个包含用户名和姓的输入文件，并创建一个包含这些用户登录名的输出文件。用户的登录名由其名的首字母和姓的最多五个字符组成。例如，如果用户名是 Jack Skellington，则登录名是 jskell。如果用户名是 Stan Lee（三个字母的姓），则登录名将是 slee。完整程序在清单 19-6 中：

```
' LoginName.sb
inFile = Program.Directory + "\Users.txt"
outFile = Program.Directory + "\LoginNames.txt"

N = 1 ' Tracks the line number
While (N > 0) ' We'll set N=0 when we detect end-of-file
  strLine = File.ReadLine(inFile, N) ' Reads the line# N
  If (strLine = "") Then ' If the string's empty
    Goto 0 ' Exits the while loop
  Else
    ' We have an entry
    idx = Text.GetIndexOf(strLine, " ") ' Finds space between 1st and last names
    firstChar = Text.GetSubText(strLine, 1, 1)
    lastName = Text.GetSubText(strLine, idx + 1, 5)
    loginName = firstChar + lastName
    loginName = Text.ConvertToLowerCase(loginName)
    File.WriteLine(outFile, N, loginName) ' Saves it to a file
    N = N + 1 ' Gets ready for the next line
  EndIf
EndWhile
```

清单 19-6：从名和姓创建登录名

我们首先给出输入和输出文件的路径（第 2–3 行）。然后启动一个循环，一次读取一行输入文件的内容（第 6–19 行）。读取一行后（第 7 行），我们检查该行是否为空，如果是（第 8 行），我们将 N 设置为 0 以结束循环（第 9 行）。否则，我们处理从输入文件读取的用户名以创建小写登录名（第 11–15 行）。首先，我们找到名和姓之间的空格（第 11 行）。接下来，我们获取名的首字母（第 12 行）和姓的前五个字母（第 13 行），将它们组合以创建登录名（第 14 行），并将登录名转换为小写（第 15 行）。然后我们将登录名写入输出文件（第 16 行），并将 N 加 1 以读取输入文件中的下一行（第 17 行）。

为了保持代码简单，我们没有添加错误检查代码。我们还假设输入文件格式正确：每行包含用户的名和姓，中间用单个空格分隔。表 19-2 显示了此程序的示例输入文件和输出文件。

