

相应目录中包含的所有文件将在 ListBox 中显示：

```csharp
DirectoryInfo dir = new DirectoryInfo(e.Node.FullPath);
listBox1.Items.Clear();
listBox1.Items.AddRange(dir.GetFiles());
```

### 测试

在 ListView 中移动！单击左侧某个特定目录时，右侧将显示其中包含的文件。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1086_0.png)

## R364 加密文件

本示例演示如何生成 CryptoStream，以对称方式根据数据加密标准 (DES)¹ 加密或解密文件。

### 界面

在启动窗体 Form1 上放置两个按钮和两个文本框（参见运行时视图）。

¹ 此处并非指通过 File 类的 Encrypt-/Decrypt 方法等实现的简单目录和文件加密。

### 源代码

```csharp
...
using System.IO;
using System.Security.Cryptography;
public partial class Form1 : Form
{
    ...
}
```

在全局级别，首先生成 DES 实现的实例。由于我们未向构造函数传递任何参数，将生成一个随机密钥，且默认属性对应常见的加密场景：

```csharp
private DESCryptoServiceProvider des = new DESCryptoServiceProvider();
```

要创建并加密的文件名：

```csharp
private string fileName = "EncryptedFile.txt";
```

一个辅助例程，用于将字符串转换为字节数组：

```csharp
public static Byte[] ConvertStringToByteArray(String s)
{
    return (new UnicodeEncoding()).GetBytes(s);
}
```

加密按钮：

```csharp
private void button1_Click(object sender, EventArgs e)
{
```

将要加密的文本复制到字节数组缓冲区：

```csharp
Byte[] byteArr = ConvertStringToByteArray(textBox1.Text);
```

在 DES 实例上生成 DES 加密器对象：

```csharp
ICryptoTransform desEncrypt = des.CreateEncryptor();
```

生成用于写入加密文件的 FileStream：

```csharp
FileStream fs = new FileStream(fileName, FileMode.Create, FileAccess.Write);
```

生成用于加密 FileStream 的 CryptoStream，其构造函数接收 FileStream 实例和 DES 加密器。流被设置为写入模式。

```csharp
CryptoStream cryptoStrm = new CryptoStream(fs, desEncrypt, CryptoStreamMode.Write);
```

最后，我们将填充了文本的字节数组写入流并关闭该流。结果将生成加密文件 EncryptedFile.txt。

```csharp
cryptoStrm.Write(byteArr, 0, byteArr.Length);
cryptoStrm.Close();
}
```

解密按钮：

```csharp
private void button2_Click(object sender, EventArgs e)
{
}
```

为现有 DES 实例生成解密器：

```csharp
ICryptoTransform desDecrypt = des.CreateDecryptor();
```

生成 FileStream 以读取加密文件：

```csharp
FileStream fs = new FileStream(FileName, FileMode.Open, FileAccess.Read);
```

生成 CryptoStream 以解密加密字节：

```csharp
CryptoStream cryptoStrm = new CryptoStream(fs, desDecrypt, CryptoStreamMode.Read);
```

读取内容并解密：

```csharp
StreamReader strmRead = new StreamReader(cryptoStrm, new UnicodeEncoding());
```

显示内容：

```csharp
textBox2.Text = strmRead.ReadToEnd();
cryptoStrm.Close();
}
```

虽然几乎没什么实用价值，但仍然很有趣，可以查看加密文件的内容：

```csharp
private void button3_Click(object sender, EventArgs e)
{
    textBox3.Text = File.ReadAllText(FileName);
}
```

### 测试

在上方文本框中输入任意文本并单击“加密”按钮。单击中间按钮后，您可以查看加密文件 EncryptedFile.txt 的内容。通过“解密”按钮，您将再次获得原始文本。

注意：在不知道密钥的情况下，几乎不可能从加密文本重建原始内容。

由于重新启动程序后也会生成新密钥，因此立即单击“解密”按钮会导致错误消息。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1089_0.png)

### 备注

如果要传递加密文件，接收方自然需要与加密文件所用密钥完全一致的密钥。该密钥对应 DESCryptoServiceProvider 对象的 Key 属性（一个字节数组）：

```csharp
File.WriteAllBytes("Key.dat", des.Key); // Absender schreibt Schlüsseldatei
des.Key = File.ReadAllBytes("Key.dat"); // Empfänger liest Schlüsseldatei
```

## R365 压缩文件

本示例将展示如何使用 GZipStream 类打包和解包文件内容。

> 注意：GZipStream 类仅适用于压缩小于 4 GB 的文件。

### 界面

在启动窗体 Form1 上放置标签为“读取源文件”、“压缩”和“解压缩”的按钮。由此，我们希望通过测试程序执行的三项基本操作也应清晰明了。

### 源代码

```csharp
...
using System.IO;
using System.IO.Compression;
```

```csharp
public partial class Form1 : Form
{

}
```

三个文件的名称，均位于应用程序目录中：

```csharp
private string QuellDatei = "Test1.txt";
private string KompDatei = "Test.zip";
private string ZielDatei = "Test2.txt";
private byte[] fileBytes = null;
```

将源文件读入缓冲区：

```csharp
private void button1_Click(object sender, EventArgs e)
{
    FileStream srml = new FileStream(QuellDatei, FileMode.Open);
    fileBytes = new byte[srml.Length];
    srml.Read(fileBytes, 0, fileBytes.Length);
    srml.Close();
}
```

### 创建压缩文件：

```csharp
private void button2_Click(object sender, EventArgs e)
{
    FileStream strm2 = new FileStream(KompDatei, FileMode.Create);
    GZipStream compStrm = new GZipStream(strm2, CompressionMode.Compress);
    compStrm.Write(fileBytes, 0, fileBytes.Length);
    compStrm.Flush(); // internen Puffer leeren
    compStrm.Close();
    strm2.Close();
}
```

### 解压缩文件：

```csharp
private void button3_Click(object sender, EventArgs e)
{
    FileStream strm3 = new FileStream(KompDatei, FileMode.Open);
    GZipStream decomprStrm = new GZipStream(strm3, CompressionMode.Decompress);
    StreamReader reader = new StreamReader(decomprStrm);
    File.WriteAllText(ZielDatei, reader.ReadToEnd());
    reader.Close();
    strm3.Close();
}
}
```

### 测试

首先，将任意文本文件保存为项目文件夹 bin\Debug 子目录下的 Test1.txt。程序启动后，依次（从上到下）点击三个按钮。

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1091_0.png)

结果中，应用程序目录中除源文件 Test1.txt 外，还将生成两个新文件 Test.zip 和 Test2.txt。比较 Test1.txt 和 Test2.txt 的内容，两者应完全相同。

| 名称 | 修改日期 | 类型 | 大小 |
|---|---|---|---|
| Compress.exe | 13.03.2008 16:39 | 应用程序 | 9 KB |
| Compress.pdb | 13.03.2008 16:39 | 程序调试数据库 | 34 KB |
| Compress.vshost.exe | 13.03.2008 16:39 | 应用程序 | 10 KB |
| Compress.vshost.exe... | 21.07.2007 02:33 | 清单文件 | 1 KB |
| Test1.bat | 15.03.2006 16:19 | 文本文档 | 1 KB |
| Test2.bat | 13.03.2008 16:39 | 文本文档 | 1 KB |
| Test.zip | 13.03.2008 16:39 | ZIP 压缩文件夹 | 1 KB |

**注意：** 如在我们的示例中，如果是非常小的文件（参见上图），则压缩效果几乎无法证明。

## R366 检测现有驱动器

（不可继承的）Environment 类提供当前环境和平台的信息。本示例展示如何使用 GetLogicalDrives 方法确定 PC 上所有逻辑驱动器的名称。

### 界面

一个窗体、一个 ListBox 和一个按钮即可。

### 源代码

```csharp
public partial class Form1 : Form
{
    ...
    private void button1_Click(object sender, EventArgs e)
    {
        foreach (string s in Environment.GetLogicalDrives())
```

