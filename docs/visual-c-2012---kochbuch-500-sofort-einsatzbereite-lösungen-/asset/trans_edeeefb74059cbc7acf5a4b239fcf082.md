
- **CRandomAccess** 包含对随机访问文件的访问方法
- **Form1** 访问 CRandomAccess 的用户界面

## 界面设计草案

打开一个新的 Windows 窗体应用程序，并根据以下图示设计启动窗体 Form1：

![](img/cc7b4a86a9b6699ba9158d9ee72abf38_1445_0.png)

## 业务模型开发

构成应用程序“智能”核心的业务模型包括类 CRandomKunde、CNewRandomFile 和 CRandomAccess。

## 类 CRandomKunde

类 CRandomKunde 通过生成长度完全相同的客户记录，为直接访问记录创造了基本前提。选择“项目/添加类...”，并添加一个新类 CRandomKunde。

该类表示单个客户记录，具有 Code、Vorname、Nachname 和 Saldo 四个属性。此外，该类拥有两个构造函数，可分别将私有字段设置为默认值或通过参数指定的值。

```
public class CRandomKunde
{
```

首先是一些常量，用于确定各记录字段的确切长度：

```
private const int _CHARARR = 15; // Char-Array: 15 Zeichen (für Vor- bzw. Nachname)
private const int _BCHAR = 2; // Unicode = 2 Byte (für ein Zeichen)
private const int _INT32 = 4; // Integer = 4 Byte (für Kunden-Code)
private const int _DOUBLE = 8; // Double = 8 Byte
```

因此记录的总长度为 72 字节，且为公开：

```
public const int SIZE = _INT32 + 2 + (_BCHAR * _CHARARR) + _DOUBLE;
```

以下是四个记录字段，稍后将作为固定长度的记录写入随机文件：

```
private int _code;
private char[] _vorName = new char[_CHARARR];
private char[] _nachName = new char[_CHARARR];
private double _saldo;
```

第一个构造函数将记录字段设置为默认值：

```
public CRandomKunde() : this(0, "", "", 0.0)
{
}
```

此外还有一个重载构造函数，用于将属性设置为特定值：

```
public CRandomKunde(int codeVal, string vorVal, string nachVal, double saldoVal)
{
    Code = codeVal;
    VorName = vorVal;
    NachName = nachVal;
    Saldo = saldoVal;
}
```

Code 属性：

```
public int Code
{
    get { return _code; }
    set { _code = value; }
}
```

Saldo 属性同样简单：

```
public double Saldo
{
    get { return _saldo; }
    set { _saldo = value; }
}
```

VorName 和 NachName 属性的实现要复杂得多，尤其是写访问需要花费精力，因为长度必须被修剪或填充为恰好 15 个字符：

```
public string VorName
{
    get { return new string(_vorName); } // String aus Char-Array erzeugen
    set
    {
        int intSize = value.Length; // Länge des übergebenen Strings bestimmen
        string vorNameStr = value;
        if (_CHARARR > intSize) // Leerzeichen anhängen falls zu kurz
            vorNameStr = value + new string(' ', _CHARARR - intSize);
        else
            vorNameStr = value.Substring(0, _CHARARR); // Zeichen abschneiden, falls zu lang
        _vorName = vorNameStr.ToCharArray(); // String in Char-Array konvertieren (15)
    }
}
```

NachName 属性的实现方式相同，因此我们在此省略详细源代码（请参阅随书光盘）：

```
public string NachName
{
    ...
}
```

## 说明

- 如果在类定义前缺少 [Serializable] 特性，这有充分的理由，因为我们无法序列化此类，因为 .NET Framework 没有提供在运行时确定记录对象确切大小的方法。即使我们仍然序列化该类，也无法保证记录的固定长度，而这又是随机访问的基本前提。

- 与其序列化该类，不如我们确保记录字段的固定长度，以便稍后将其作为普通字节流写入文件。对于 code 和 saldo 字段，保证固定长度不是问题，因为 int 和 double 的长度已知（分别为 4 和 8 字节）。

- 满足 vorName 和 nachName 字符数组固定长度的要求稍微困难一些。这里 get 和 set 访问器必须确保两个字段都能作为每个恰好 15 个字符的 char 数组存储。

- set 方法接收任意长度的字符串作为参数。通过填充空格或截断字符，将此字符串修剪为与 char 数组长度相匹配。因此，记录的总长度始终为 4 + 30 + 30 + 8 = 72 字节。

## 类 CNewRandomFile

选择“项目|添加类...”，并添加一个名为 CNewRandomFile 的新类。该类是静态的（因此无法实例化），专门用于创建（空的）随机访问文件。

```
...
using System.IO;
public static class CNewRandomFile
{

```

该类导出一个名为 createRandomFile() 的方法，将所需的记录数量（recCount）和要创建的文件名（fileName）作为参数传递：

```
public static void createRandomFile(int recCount, string fileName)
{
    CRandomKunde biRecord = new CRandomKunde(); // leerer Datensatz
    FileStream fileOut = null; // Stream für Schreiben serialisierter Daten
    BinaryWriter binOut = null; // schreibt Stream byteweise in Datei
    try
{
```

创建用于写入记录的 FileStream 对象：

```
fileOut = new FileStream(fileName, FileMode.Create, FileAccess.Write);
```

设置文件长度（SIZE 是类 CRandomKunde 的公共常量！）：

```
fileOut.SetLength(CRandomKunde.SIZE * recCount);
```

创建用于写入字节的对象：

```
binOut = new BinaryWriter(fileOut);
```

依次将空记录写入文件：

```
for (int i = 0; i < recCount; i++)
{
    fileOut.Position = i * CRandomKunde.SIZE; // nächste Position
    binOut.Write(biRecord.Code);
    binOut.Write(biRecord.VorName);
    binOut.Write(biRecord.NachName);
    binOut.Write(biRecord.Saldo);
}
```

BinaryWriter 的 Write 方法为每种简单数据类型都有重载：

```
MessageBox.Show("Datei " + fileName + " wurde erzeugt!", "Erfolg",
                MessageBoxButtons.OK, MessageBoxIcon.Information);
```

此处不应省略错误处理：

```
catch(IOException)
{
    MessageBox.Show("Fehler beim Schreiben der Datei", "Fehler",
                    MessageBoxButtons.OK, MessageBoxIcon.Error);
}
if (fileOut != null) fileOut.Close(); // FileStream schließen
if (binOut != null) binOut.Close(); // BinaryWriter schließen
}
```

## 注释

- 基于指定的文件名创建一个 FileStream 对象，该对象要么创建新文件，要么覆盖现有文件。

- 要将字节写入文件，我们使用 BinaryWriter 类，其构造函数将 System.IO.Stream 类的实例作为参数。

- 记录的字段暂时用 CRandomKunde 类的“虚拟值”填充，即私有字段 Code、VorName、NachName 和 Saldo 的（空）默认值。

## 类 CRandomAccess

选择“项目/添加类...”，并添加一个名为 CRandomAccess 的新类。该类同样是静态的，并封装了所有文件操作。

```
...
using System.IO;
using System.Windows.Forms;
...
public static class CRandomAccess
{
    private static string fileName; // Dateiname
    private static int recordCount; // max. Anzahl der Records
    private static int fldWrn = 1; // Datensatzzeiger
}
```

由于静态类没有公共构造函数，因此所需的初始化被转移到 InitFile() 方法中：

```
public static void initFile(string fName, int rCount)
{
    fileName = fName;
    recordCount = rCount;
}
```

如果随机访问文件尚不存在，则创建它：

```
if (File.Exists(fileName))
{
    CNewRandomFile.CreateRandomFile(recordCount, fileName);
}
```

首先是两个辅助方法，最终用于在输入界面中显示客户对象，或者反过来，将输入界面的内容放入客户对象中
