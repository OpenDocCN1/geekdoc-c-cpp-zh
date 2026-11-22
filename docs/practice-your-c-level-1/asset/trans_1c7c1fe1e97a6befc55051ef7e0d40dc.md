

## 第 15 章。文件系统 I：路径与目录处理

能够访问和操作文件及其关联目录是任何计算机语言中的关键技能。本章是众多章节中的第一个，旨在确保你熟练掌握计算机文件系统。本章中的练习包括目录路径处理，以及目录的创建和操作（移动、重命名、删除等）。

建议读者在本章及后续章节中仔细编写解决方案，因为编写不当的文件处理代码可能导致发生异常。我们将在本书后面介绍异常的概念。

本章使用的关键类是 Directory 类和 Environment 类。

| Content |
|---|
| 1. 编写一个程序，获取并打印当前工作目录的路径。<br>你可以使用以下两种方式之一来检索包含当前工作目录位置的字符串：<br>Directory.GetCurrentDirectory()<br>或<br>Environment.CurrentDirectory;<br>请参见下面解决方案中两者的用法。<br>using System;<br>using System.IO;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string dir01 = Directory.GetCurrentDirectory();<br>            string dir02 = Environment.CurrentDirectory;<br>            Console.WriteLine(dir01);<br>            Console.WriteLine(dir02);<br>            Console.ReadKey();<br>        }<br>    }<br>} |
| 2. 编写一个程序，将桌面的目录路径打印到控制台。<br>using System;<br>namespace PracticeYourCSharp<br>{<br>    class Program<br>    {<br>        static void Main(string[] args)<br>        {<br>            string myDesktop = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);<br>            Console.WriteLine(myDesktop);<br>            Console.ReadKey();<br>        }<br>    }<br>} |

- 3. 将当前工作目录的路径设置为桌面。之后，打印当前工作目录的路径以确认它确实已被修改。

  提示：Environment.CurrentDirectory

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

              // Now print out its value to the console just to confirm...
              string dir02 = Environment.CurrentDirectory;
              Console.WriteLine("the current directory is {0}", dir02);
          }
      }
  }
  ```

- 4. 编写一个程序，判断桌面上是否存在名为 Dir_A 的目录，并将结果告知用户。

  提示：Directory.Exists()

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_A";
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist)
                  Console.WriteLine("Yes, the directory exists on the desktop!");
              else
                  Console.WriteLine("No, the directory does not exist on the desktop");
              Console.ReadKey();
          }
      }
  }
  ```

- 5. 在桌面上创建以下每个目录：Dir_A、Dir_B、Dir_C、Dir_D 和 Dir_E，首先确认它们不存在。

  提示：Directory.CreateDirectory()

  ```csharp
  using System;
  using System.IO;

  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string[] sDirNames = new string[] { "Dir_A", "Dir_B", "Dir_C", "Dir_D", "Dir_E" };
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);

              foreach (string s in sDirNames)
              {
                  DoesExist = Directory.Exists(s);
                  if (DoesExist == false)
                  {
                      Directory.CreateDirectory(s);
                      Console.WriteLine("Directory {0} has been created in {1}", s,
                          Environment.CurrentDirectory);
                  }
                  else
                      Console.WriteLine("The directory {0} already exists in {1}", s,
                          Environment.CurrentDirectory);
                  Console.ReadKey();
              }
          }
      }
  }
  ```

- 6. 编写一个程序，在先前创建的 Dir_A 中创建子目录 Dir_A_1、Dir_A_2、Dir_A_3、Dir_A_4 和 Dir_A_5。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string[] sDirNames = new string[] {"Dir_A_1", "Dir_A_2", "Dir_A_3", "Dir_A_4", "Dir_A_5"};
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              Directory.SetCurrentDirectory("Dir_A"); // So we move to the proper directory.
   
              //Now create the sub-directories therein
              foreach (string s in sDirNames)
              {
                  DoesExist = Directory.Exists(s);
                  if (DoesExist == false)
                  {
                      Directory.CreateDirectory(s);
                      Console.WriteLine("Directory {0} has been created", s);
                  }
                  else
                      Console.WriteLine("The directory {0} already exists", s);
                  Console.ReadKey();
              }
          }
      }
  }
  ```

- 7. 删除刚创建的空子目录 Dir_A_4。

  提示：Directory.Delete()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_A_4";
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              Directory.SetCurrentDirectory("Dir_A"); // So we move to the proper directory.
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist == true)
              {
                  Directory.Delete(sDirName);
                  Console.WriteLine("Directory {0} has been deleted", sDirName);
              }
              else
                  Console.WriteLine("The directory {0} was not existent", sDirName);
              Console.ReadKey();
          }
      }
  }
  ```

  注意：使用 Windows 资源管理器查看目录 Dir_A，确认相关子目录确实已被删除。

- 8. 编写一个程序，删除在桌面上创建的目录 Dir_E。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              bool DoesExist = false;
              string sDirName = "Dir_E";
              Environment.CurrentDirectory = Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              DoesExist = Directory.Exists(sDirName);
              if (DoesExist == true)
              {
                  Directory.Delete(sDirName);
                  Console.WriteLine("Directory {0} has been deleted", sDirName);
              }
              else
                  Console.WriteLine("The directory {0} was not existent", sDirName);
              Console.ReadKey();
          }
      }
  }
  ```

- 9. 打印桌面上所有目录的名称。

  提示：Directory.GetDirectories()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              string[] sDirNames;
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              sDirNames = Directory.GetDirectories(Environment.CurrentDirectory);
              if (sDirNames.Length == 0)
              {
                  Console.WriteLine("There are no directories on the desktop");
              }
              else
              {
                  Console.WriteLine("Here is the list of directories:");
                  foreach (string s in sDirNames)
                  {
                      Console.WriteLine("\t{0}", s);
                  }
              }
              Console.ReadKey();
          }
      }
  }
  ```

- 10. 打印桌面上所有文件的名称。

  提示：Directory.GetFiles()

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {
          static void Main(string[] args)
          {
              string[] sDirNames;
              Environment.CurrentDirectory =
                  Environment.GetFolderPath(Environment.SpecialFolder.Desktop);
              sDirNames = Directory.GetFiles(Environment.CurrentDirectory);
              if (sDirNames.Length == 0)
                  Console.WriteLine("There are no files on the desktop");
              else
              {
                  Console.WriteLine("Here is the list of files:");
                  foreach (string s in sDirNames)
                  {
                      Console.WriteLine("\t{0}", s);
                  }
              }
              Console.ReadKey();
          }
      }
  }
  ```

- 11. 列出桌面上所有扩展名为 .doc 的文件名。

  注意：这段代码运行可能需要一段时间，因为其运行时间取决于桌面上的子目录数量。

  ```csharp
  using System;
  using System.IO;
  namespace PracticeYourCSharp
  {
      class Program
      {

