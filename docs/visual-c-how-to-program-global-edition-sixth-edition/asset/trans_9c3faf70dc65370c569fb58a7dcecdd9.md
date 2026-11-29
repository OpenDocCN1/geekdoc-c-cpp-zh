

```csharp
// Fig. 17.14: LINQToFileDirectoryForm.cs
// Using LINQ to search directories and determine file types.
using System;
using System.Collections.Generic;
using System.Linq;
using System.Windows.Forms;
using System.IO;

namespace LINQToFileDirectory
{
   public partial class LINQToFileDirectoryForm : Form
   {
      // store extensions found, and number of each extension found
      Dictionary<string, int> found = new Dictionary<string, int>();

      // parameterless constructor
      public LINQToFileDirectoryForm()
      {
         InitializeComponent();
      }

      // handles the Search Directory Button's Click event
      private void searchButton_Click(object sender, EventArgs e)
      {
         // check whether user specified path exists
         if (!string.IsNullOrEmpty(pathTextBox.Text) &&
            !Directory.Exists(pathTextBox.Text))
         {
            // show error if user does not specify valid directory
            MessageBox.Show("Invalid Directory", "Error",
               MessageBoxButtons.OK, MessageBoxIcon.Error);
         }
         else
         {
            // directory to search; if not specified use current directory
            string currentDirectory =
               (!string.IsNullOrEmpty(pathTextBox.Text)) ?
               pathTextBox.Text : Directory.GetCurrentDirectory();

            directoryTextBox.Text = currentDirectory; // show directory

            // clear TextBoxes
            pathTextBox.Clear();
            resultsTextBox.Clear();

            SearchDirectory(currentDirectory); // search the directory

            // allow user to delete .bak files
            CleanDirectory(currentDirectory);

            // summarize and display the results
            foreach (var current in found.Keys)
            {
                // display the number of files with current extension
                resultsTextBox.AppendText(
                    $"{found[current]} {current} files." +
                    Environment.NewLine);
            }

            found.Clear(); // clear results for new search
         }
      }

      // search directory using LINQ
      private void SearchDirectory(string folder)
      {
          // files contained in the directory
          string[] files = Directory.GetFiles(folder);

          // subdirectories in the directory
          string[] directories = Directory.GetDirectories(folder);

          // find all file extensions in this directory
          var extensions =
              from file in files
              group file by Path.GetExtension(file);

          foreach (var extension in extensions)
          {
              if (found.ContainsKey(extension.Key))
              {
                  found[extension.Key] += extension.Count(); // update count
              }
              else
              {
                  found[extension.Key] = extension.Count(); // add count
              }
          }

          // recursive call to search subdirectories
          foreach (var subdirectory in directories)
          {
              SearchDirectory(subdirectory);
          }
      }

      // allow user to delete backup files (.bak)
      private void CleanDirectory(string folder)
      {
          // files contained in the directory
          string[] files = Directory.GetFiles(folder);

          // subdirectories in the directory
          string[] directories = Directory.GetDirectories(folder);

          // select all the backup files in this directory
          var backupFiles =
              from file in files
              where Path.GetExtension(file) == ".bak"
              select file;

          // iterate over all backup files (.bak)
          foreach (var backup in backupFiles)
          {
              DialogResult result = MessageBox.Show(
                  $"Found backup file {Path.GetFileName(backup)}. Delete?",
                  "Delete Backup", MessageBoxButtons.YesNo,
                  MessageBoxIcon.Question);

              // delete file if user clicked 'yes'
              if (result == DialogResult.Yes)
              {
                  File.Delete(backup); // delete backup file
                  --found["*.bak"]; // decrement count in Dictionary
              }

              // if there are no .bak files, delete key from Dictionary
              if (found["*.bak"] == 0)
              {
                  found.Remove("*.bak");
              }
          }

          // recursive call to clean subdirectories
          foreach (var subdirectory in directories)
              CleanDirectory(subdirectory);
      }
   }
}
```

a) 在输入要搜索的目录并按“搜索目录”后的 GUI

![](img/0bb58a0bf8cd9ce396869b1f2d921360_774_0.png)

b) 出现以确认删除 .bak 文件的对话框

![](img/0bb58a0bf8cd9ce396869b1f2d921360_774_1.png)

### 方法 SearchDirectory

第 36–38 行获取当前目录（如果用户未指定路径）或指定的目录。第 46 行将目录名传递给 **递归** 方法 `SearchDirectory`（第 65–95 行）。第 68 行调用 `Directory` 方法 `GetFiles` 以获取包含指定目录中文件名的字符串数组。第 71 行调用 `Directory` 方法 `GetDirectories` 以获取包含指定目录中子目录名的字符串数组。

第 74–76 行使用 LINQ 获取文件数组中的文件扩展名。`Path` 方法 `GetExtension` 获取指定文件名的扩展名。我们使用 LINQ `group by` 子句按文件扩展名对结果进行分组。对于 LINQ 查询返回的每个文件名-扩展名组，第 78–88 行使用 LINQ 方法 `Count` 来确定该扩展名在文件数组中出现的次数。

类 `LINQToFileDirectoryForm` 使用一个 `Dictionary`（在第 14 行声明）来存储每个文件扩展名以及具有该扩展名的文件名的相应数量。`Dictionary`（命名空间 `System.Collections.Generic`）是 **键值对** 的集合，其中每个键都有一个相应的 `value`。类 `Dictionary` 是一个 `generic` 类，就像类 `List`（在第 9.4 节中介绍）一样。第 14 行表明 `Dictionary` found 包含字符串和 int 的对，分别表示文件扩展名和具有这些扩展名的文件数量。第 80 行使用 `Dictionary` 方法 `ContainsKey` 来确定指定的文件扩展名之前是否已放入 `Dictionary` 中。如果该方法返回 `true`，第 82 行将给定扩展名的文件数量添加到 `Dictionary` 中存储的该扩展名的当前总数。否则，第 86 行将新的 `key-value pair` 插入 `Dictionary` 中，用于新的文件扩展名及其扩展名计数。第 91–94 行递归地为当前目录中的每个子目录调用 `SearchDirectory`——取决于文件和文件夹的数量，此操作可能需要大量时间才能完成。

### 方法 CleanDirectory

当方法 `SearchDirectory` 返回时，第 49 行调用 `CleanDirectory`（第 98–139 行）来搜索所有扩展名为 `.bak` 的文件。第 101 行和第 104 行分别获取当前目录中的文件名列表和目录名列表。第 107–110 行中的 LINQ 查询定位当前目录中所有具有 `.bak` 扩展名的文件名。第 113–132 行遍历结果并询问用户是否应删除每个文件。如果用户在对话框中单击 **是**，第 123 行使用 `File` 方法 `Delete` 从磁盘删除文件，第 124 行从 `.bak` 文件的总数中减去 1。如果剩余的 `.bak` 文件数量为 0，第 129 行使用 `Dictionary` 方法 `Remove` 从 `Dictionary` 中删除 `.bak` 文件的键值对。第 135–138 行递归地为当前目录中的每个子目录调用 `CleanDirectory`。检查完每个子目录中的 `.bak` 文件后，方法 `CleanDirectory` 返回，第 52–58 行显示文件扩展名及每个扩展名的文件数量摘要。第 52 行使用 `Dictionary` 属性 `Keys` 获取所有键。第 56 行使用 `Dictionary` 的索引器获取当前键的值。最后，第 60 行使用 `Dictionary` 方法 `Clear` 删除 `Dictionary` 的内容。

## 17.10 总结

在本章中，您使用文件处理来操作持久数据。我们概述了 `System.IO` 命名空间中的几个文件处理类。我们展示了如何使用顺序访问文件处理来操作文本文件中的记录。然后我们讨论了文本文件处理与对象序列化之间的区别，并使用序列化将整个对象存储到文件中并从文件中检索整个对象。最后，您使用类 File 来操作文件，并使用类 Directory 和 DirectoryInfo 来操作目录。

在第 18 章中，我们开始了为期四章的算法和数据结构讨论。第 18 章介绍了用于在数组中查找项的各种搜索算法以及用于将数组元素按升序排列的排序算法。我们还使用 Big O 表示法来表示算法的最坏情况运行时间。

## 摘要

## 第 17.1 节 简介

- 文件用于长期保留大量数据。
- 存储在文件中的数据通常称为持久数据。
- 计算机将文件存储在二级存储设备上。

## 第 17.2 节 文件和流

- C# 将每个文件视为字节的顺序流。
- 通过创建与流关联的对象来打开文件。
- 流在文件和程序之间提供通信通道。
- C# 中的文件处理需要 System.IO 命名空间。
- 类 Stream 提供将流表示为字节的功能。该类是抽象类，因此无法实例化此类的对象。
- 类 FileStream、MemoryStream 和 BufferedStream 继承自类 Stream。
- 类 FileStream 可用于读取顺序访问文件中的数据并向其中写入数据。
- 类 MemoryStream 使数据能够直接在内存中传输——这比其他类型的数据传输（例如，与磁盘之间）快得多。
- 类 BufferedStream 使用缓冲区向流或从流传输数据。缓冲区通过将每个输出操作定向到足够大的缓冲区（可容纳许多输出操作的数据）来增强 I/O 性能。然后，每次缓冲区填满时，都会在一次大型物理输出操作中执行向输出设备的实际传输。缓冲区也可用于加速输入操作。

## 第 17.3 节 创建顺序访问文本文件

- C# 对文件不强加任何结构。您必须根据应用的要求对文件进行结构化。
- SaveFileDialog 是一个模式对话框——用户必须与对话框交互才能关闭它。
- StreamWriter 的构造函数接收一个 FileStream，用于指定要写入文本的文件。

## 第 17.4 节 从顺序访问文本文件读取数据

- 数据存储在文件中，以便在需要时可以检索并进行处理。
- 要从文件中顺序检索数据，程序通常从文件开头开始，连续读取直到找到所需数据。在程序执行期间，有时需要多次顺序处理文件。
- OpenFileDialog 允许用户选择要打开的文件。方法 ShowDialog 显示对话框。

