

```
File.WriteAllText("highscores.csv", allHighScoresText);
}
```

要将文件读回并重新组装您的高分列表，您可以先读取文件的全部文本，然后 *parse*（将一块文本拆分为更小、更有意义的组件的过程）该文本，并将其转换回我们的高分列表。

以下代码读取我们刚刚创建的高分文件，并将其转换回高分列表：

```
public HighScore[] LoadHighScores(string fileName)
{
   string[] highScoresText = File.ReadAllLines(fileName);

   HighScore[] highScores = new HighScore[highScoresText.Length];
   for (int index = 0; index < highScoresText.Length; index++)
   {
      string[] tokens = highScoresText[index].Split(';');

      string name = tokens[0];
      int score = Convert.ToInt32(tokens[1]);

      highScores[index] = new HighScore { Name = name, Score = score };
   }

   return highScores;
}
```

您可以看到，当我们从文件中读取内容时，**Split** 方法将成为我们的好帮手。它将一个字符串拆分成更小的字符串，在遇到特定字符（如本例中的逗号）处进行拆分。

**Convert** 类有许多不同的方法可用于转换为不同类型，因此请选择您需要的方法，将传入的字符串转换为您需要的类型。

## 文本文件

处理基于文本的文件 I/O 还有另一种方法，它要复杂得多，但允许我们一次读写少量内容，而不是一次性全部读写。

### 写入文件

我们将再次从 **File** 类开始，但这次，我们不再一次性写出整个文件，而是仅打开文件以进行写入。这样做，我们将得到一个 **FileStream** 对象，我们将其包装在 **TextWriter** 对象中以简化过程，并使用它根据需要写入内容。

```
FileStream fileStream = File.OpenWrite(@"C:\Place\Full\Path\Here3.txt");
StreamWriter writer = new StreamWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```

**OpenWrite** 方法返回一个 **FileStream** 对象。我们可以直接使用 **FileStream** 对象，但它非常低级。例如，写入单个字节。由于我们不想一辈子都在搬运字节，因此我们将 FileStream 对象包装在 StreamWriter 对象中，后者在更高级别工作，我们可以要求它使用 Write 方法写入字符串、int 或其他内容。

写入完成后，我们调用 Close 方法来释放与文件的任何连接。

### 读取文件

以这种方式读取文件实际上比写入更麻烦。问题是，当我们将内容写入文件时，没有真正的方法知道它是如何结构化的，以便读取回来。因此，一种方法是回退到我们之前看到的 File.ReadAllLines 方法。您可以根据需要混合使用。但了解如何以镜像我们写入这些文件的方式读取文件仍然是值得的。

请记住，这会稍微复杂一些，因为我们需要以比写入文件时稍低的级别进行操作。在大多数情况下，回到早期版本将是最简单的。

```
FileStream fileStream = File.OpenRead("C:/Place/Full/Path/Here3.txt");
StreamReader reader = new StreamReader(fileStream);
```

```
// Read a single character at a time.
char nextCharacter = (char)reader.Read();
```

```
// Read multiple characters at a time.
char[] bufferToPutStuffIn = new char[2];
reader.Read(bufferToPutStuffIn, 0, 2);
string whatWasRead = new string(bufferToPutStuffIn);
```

```
// Read a full line at a time.
string restOfLine = reader.ReadLine();
reader.Close();
```

与写入一样，我们首先打开文件，这次使用 OpenRead 方法。然后我们将 FileStream 对象包装在 TextReader 中，然后就可以开始读取了。

要读取单个字符，可以使用 Read() 方法。它返回一个 int，因此您需要将其强制转换为 char。

您还可以使用 Read 方法的不同重载来一次读取大量文本。从上面的示例可以看出，要使用此方法，您需要创建一个 char 数组，并将其传递给 Read 方法。您还需要指定在数组中开始写入的索引（此处我们使用 0）以及要读取的字符数（此例中为 2）。此代码还显示了如何轻松将字符数组转换为字符串。

TextReader 类还有几个其他方法您可能会发现很有价值，所以如果您真的想走这条路，请看看它还有哪些其他方法。

完成后，我们调用 Close 方法以确保不再与文件连接。

## 二进制文件

二进制文件有几个优点。首先，二进制文件通常比基于文本的文件占用空间更小。其次，数据在某种程度上被“加密”了。（我在这里非常宽松地使用这个术语，因为这并非真正的加密。）由于它不是文本，人们不能直接打开并读取它。它在某种程度上保护了您的数据。

### 写入文件

您会发现这与上一节中的基于文本的版本非常相似。写入二进制文件的代码是相同的，只是使用 **BinaryWriter** 而不是 **StreamWriter**：

```
```
```csharp
FileStream fileStream = File.OpenWrite("C:/Place/Full/Path/Here4.txt");
BinaryWriter writer = new BinaryWriter(fileStream);

writer.Write(3);
writer.Write("Hello");

writer.Close();
```
```
```

与之前一样，我们打开一个与要处理的文件连接的 **FileStream**，使用 **OpenWrite**。不过，这次我们将其包装在 **BinaryWriter** 中，而不是 **TextWriter**。

然后我们可以调用任意数量的 **Write** 方法。完成后，我们调用 **Close** 来释放与文件的连接。

### 读取文件

读取二进制文件实际上比基于文本的版本要简单得多。

```
```
```csharp
FileStream fileStream = File.OpenRead("C:/Place/Full/Path/Here4.txt");
BinaryReader reader = new BinaryReader(fileStream);

int number = reader.ReadInt32();
string text = reader.ReadString();

reader.Close();
```
```
```

我们打开文件并将 **FileStream** 对象包装在 **BinaryReader** 中。不过，现在我们可以简单地调用 **BinaryReader** 的各种 **Read**() 版本——**ReadInt32** 用于 int，**ReadString** 用于字符串，**ReadInt16** 用于 short，等等。

完成后，我们调用 **Close** 来关闭与文件的连接。

## 错误处理和异常

- **简而言之**
- 异常是 C# 的内置错误处理机制。
- 异常将有关问题的信息封装在一个对象中，并从发现问题的方法“抛出”回调用堆栈，直到找到可以捕获/处理错误的位置，或者直到到达调用堆栈顶端并终止您的程序。
- 如果您知道正在运行的代码可能会引起问题，请将其包装在 try-catch 块中，在 catch 块的括号中放置异常类型：try { /* 此处是否抛出异常？ */ } catch(Exception e) { /* 此处处理问题 */ }
- 您可以捕获 Exception 或任何从 Exception 派生的类型（例如，FormatException）。捕获更具体的类型只会捕获该类型的错误，将其他类型留给其他 catch 块。
- 您可以将多个 catch 块串联在一起，从最具体到最不具体的异常类型：try { catch(FormatException e) { /* 此处处理格式错误 */ } catch(Exception e) { /* 此处处理所有其他错误 */ }
- 您可以通过从 Exception 类派生来创建自己的异常类型。
- 如果您的代码发现问题，可以使用 throw 关键字启动异常：throw new Exception("An error has occurred.")
- 异常筛选器允许您仅在满足某些条件时捕获异常，让其他异常继续进入另一个 catch 子句：catch(Exception e) if(e.Message == "Message")

到目前为止，我们在这本书里一直假装程序中的一切都按计划进行。但现实是，事情并非如此。有时，一个方法正在运行，试图完成它的工作，却发现出了严重的问题。

