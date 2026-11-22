

## 输入/输出实用工具单元

System.IOUtils 单元是运行时库中相对较新的补充。它定义了三个记录，其中包含大部分类方法：TDirectory、TPath 和 TFile。

虽然 TDirectory 用于浏览文件夹并查找其文件和子文件夹这一点显而易见，但 TPath 和 TFile 之间的区别可能不太清楚。TPath 用于操作文件名和目录名，具有提取驱动器、不带路径的文件名、扩展名等的方法，也可用于操作 UNC 路径。而 TFile 记录则允许你检查文件时间戳和属性，还可以操作文件，例如向其中写入或复制它。

通常，查看示例会很有价值。IOFilesInFolder 应用程序项目可以提取给定文件夹的所有子文件夹，并可以获取该文件夹下具有特定扩展名的所有文件。

## 提取子文件夹

该程序可以使用 TDirectory 记录的 GetDirectories 方法，将参数 TSearchOption.soAllDirectories 传递给它，从而用目录下的文件夹列表填充列表框。结果是一个字符串数组，你可以对其进行枚举：

```
procedure TFormIOFiles.btnSubfoldersClick(Sender: TObject);
var
  pathList: TStringDynArray;
  strPath: string;
begin
  if TDirectory.Exists (edBaseFolder.Text) then
    begin
      ListBox1.Items.Clear;
      pathList := TDirectory.GetDirectories(edBaseFolder.Text,
        TSearchOption.soAllDirectories, nil);
      for strPath in pathList do
        ListBox1.Items.Add (strPath);
    end;
end;
```

## 搜索文件

程序的第二个按钮允许你获取这些文件夹中的所有文件，方法是基于给定掩码使用 GetFiles 调用扫描每个目录。你可以将类型为 TFilterPredicate 的匿名方法传递给 GetFiles 的重载版本，以实现更复杂的过滤。

此示例使用更简单的基于掩码的过滤，并填充一个内部字符串列表。然后在删除完整路径、仅保留文件名后，将该字符串列表的元素复制到用户界面。由于调用 GetDirectories 方法只能获取子文件夹而不能获取当前文件夹，因此程序先在当前文件夹中搜索，然后再查看每个子文件夹：

```
procedure TFormIOFiles.btnPasFilesClick(Sender: TObject);
var
  pathList, filesList: TStringDynArray;
  strPath, strFile: string;
begin
  if TDirectory.Exists (edBaseFolder.Text) then
  begin
    // clean up
    ListBox1.Items.Clear;

    // search in the given folder
    filesList := TDirectory.GetFiles (edBaseFolder.Text, '*.pas');
    for strFile in filesList do
      sFilesList.Add(strFile);

    // search in all subfolders
    pathList := TDirectory.GetDirectories(edBaseFolder.Text,
      TSearchOption.soAllDirectories, nil);
    for strPath in pathList do
    Begin
      filesList := TDirectory.GetFiles (strPath, '*.pas');
      for strFile in filesList do
        sFilesList.Add(strFile);
    end;

    // now copy the file names only (no path) to a listbox
    for strFile in sFilesList do
      ListBox1.Items.Add (TPath.GetFileName(strFile));
  end;
end;
```

在最后几行中，TPath 的 GetFileName 函数用于从文件的完整路径中提取文件名。TPath 记录还有其他一些有趣的方法，包括 GetTempFileName、GetRandomFileName、用于合并路径的方法、一些用于检查路径是否有效或包含非法字符的方法，以及更多。

## 流简介

如果 IOUtils 单元用于查找和操作文件，而当你想要读取或写入文件（或任何其他类似的顺序访问数据结构）时，可以使用 TStream 类及其众多派生类。TStream 抽象类只有少数属性（大小和 Position），以及所有流类共享的基本接口，主要是 Read 和 Write 方法。这个类表达的概念是顺序访问。每次读取或写入若干字节后，当前位置会随之推进相同的字节数。对于大多数流，你可以将位置向后移动，但也可能存在单向流。

## 常见流类

如前所述，Classes 单元定义了多个具体流类……包括以下几种：

- THandleStream 定义了通过文件句柄引用的磁盘文件流。
- TFileStream 定义了通过文件名引用的磁盘文件流。
- TBufferedFileStream 是一种优化的磁盘文件流，使用内存缓冲区以获得额外性能。该流类在 Delphi 10.1 Berlin 中引入。
- TMemoryStream 定义了内存中的数据流，也可以使用指针访问。
- TBytesStream 表示内存中的字节流，也可以像字节数组一样访问。
- TStringStream 将流与内存中的字符串关联。
- TResourceStream 定义了可以读取链接到应用程序可执行文件中的资源数据的流。

## 使用流

创建和使用流可以很简单，即创建特定类型的变量并调用组件的方法从文件加载内容。例如，给定一个流和一个备忘录组件，你可以写：

```
astream := TFileStream.Create (FileName, fmOpenRead);
Memo1.Lines.LoadFromStream (astream);
```

如你在此代码中所见，文件流的 Create 方法有两个参数：文件名和指示请求访问模式的某些标志。如前所述，流支持读取和写入操作，但这些操作相当底层，因此我更建议使用下一节中讨论的读取器和写入器类。

直接使用流提供的功能是全面操作，例如像上面代码片段中那样加载整个流，或者将一个流复制到另一个流：

```
procedure CopyFile (SourceName, TargetName: String);
var
  Stream1, Stream2: TFileStream;
begin
  Stream1 := TFileStream.Create (SourceName, fmOpenRead);
  try
    Stream2 := TFileStream.Create (TargetName,
      fmOpenWrite or fmCreate);
    try
      Stream2.CopyFrom (Stream1, Stream1.Size);
    finally
      Stream2.Free;
    end
  finally
    Stream1.Free;
  end
end;
```

## 使用读取器和写入器

向流写入和从流读取的一种非常好的方法是使用 RTL 中的读取器和写入器类。Classes 单元中定义了六个读取和写入类：

- TStringReader 和 TStringWriter 操作内存中的字符串（直接或使用 TStringBuilder）
- TStreamReader 和 TStreamWriter 操作通用流（文件流、内存流等）
- TBinaryReader 和 TBinaryWriter 操作二进制数据而非文本。

每个文本读取器实现几种基本读取技术：

```
function Read: Integer; overload;
function ReadLine: string;
function ReadToEnd: string;
```

每个文本写入器都有两组重载操作，不带（write）和带（writeLine）行结束符分隔符。以下是第一组：

```
procedure write(Value: Boolean); overload;
procedure write(Value: Char); overload;
procedure write(const Value: TCharArray); overload;
procedure write(Value: Double); overload;
procedure write(const Value: Int64); overload;
procedure write(Value: Integer); overload;
procedure write(Value: Int64); overload;
procedure write(Value: Object); overload;
procedure write(Value: Single); overload;
procedure write(const Value: string); overload;
procedure write(Value: Cardinal); overload;
procedure write(Value: UInt64); overload;
procedure write(const Format: string;
  Args: array of const); overload;
procedure Write(Value: TCharArray;
  Index, Count: Integer); overload;
```

## 文本读取器和写入器

向流写入时，TStreamWriter 类使用流，或使用文件名、追加/创建属性以及作为参数传递的 Unicode 编码创建一个流。

因此，我们可以像我在 Readerwriter 应用程序项目中所做的那样写：

```
var
sw: TStreamWriter;
begin
sw := TStreamWriter.Create('test.txt',
False, TEncoding.UTF8);
try
sw.WriteLine ('Hello, world');
sw.writeline ('Have a nice day');
sw.WriteLine (Left);
finally
sw.Free;
end;
```

对于 TStreamReader，你可以同样在流或文件上工作（在这种情况下，它可以从 UTF BOM 标记检测编码）：

```
var
sr: TStreamReader;
begin
sr := TStreamReader.Create('test.txt', True);
try
while not sr.EndOfStream do
Memo1.Lines.Add (sr.ReadLine);
finally
sr.Free;
end;
```

注意你如何检查 EndOfStream 状态。与直接使用文本流（甚至字符串）相比，这些类特别易于使用，并且性能良好。

## 二进制读取器和写入器

TBinaryReader 和 TBinaryWriter 类用于管理二进制数据而非文本文件。这些类通常封装一个流（文件流或任何类型的内存流，包括套接字和数据库表 BLOB 字段），并具有重载的 Read 和 Write 方法。

