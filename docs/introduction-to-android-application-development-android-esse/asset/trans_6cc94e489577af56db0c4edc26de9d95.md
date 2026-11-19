

{(续)}
String strFileContents = "Some text to write to the file.";
fos = openFileOutput("Filename.txt", MODE_PRIVATE);
fos.write(strFileContents.getBytes());
fos.close();

我们可以通过以 MODE_APPEND 模式打开文件来追加数据：

```
import java.io.FileOutputStream;
...
FileOutputStream fos;
String strFileContents = "More text to write to the file.";
fos = openFileOutput("Filename.txt", MODE_APPEND);
fos.write(strFileContents.getBytes());
fos.close();
```

我们创建的文件在 Android 文件系统上的路径如下：

```
/data/data/package name/files/Filename.txt
```

图 15.1 显示了一个 Activity 的屏幕截图，该 Activity 配置为收集用户的文本输入，并在单击 Send 时将信息写入文本文件。

![](img/931f28a06e14c31e8292242490ebd567_403_0.png)

图 15.1 一个能够写入文本文件的 Activity 的屏幕截图。

## 从默认应用程序目录读取文件

同样，我们有一个读取存储在默认 files 子目录中文件的快捷方式。以下代码片段打开名为 Filename.txt 的文件以执行读取操作：

```
import java.io.FileInputStream;
...
String strFileName = "Filename.txt";
FileInputStream fis = openFileInput(strFileName);
```

图 15.2 显示了一个 Activity 的屏幕截图，该 Activity 在启动时配置为从文本文件读取信息。

### 按字节读取原始文件

你使用标准 Java 方法处理文件读取和文件写入操作。java.io.InputStreamReader 和 java.io.BufferedReader 用于从不同类型的原始文件类型读取字节和字符。以下是一个简单示例，演示如何逐行读取文本文件并将其存储在 StringBuffer 中：

```
FileInputStream fis = openFileInput(filename);
StringBuffer sBuffer = new StringBuffer();
BufferedReader dataIO = new BufferedReader(new InputStreamReader(fis));
String strline = null;
while ((strline = dataIO.readLine()) != null) {
    sBuffer.append(strline + "\n");
}
dataIO.close();
fis.close();
```

## 读取 XML 文件

Android SDK 包含用于处理 XML 文件的多种实用程序，包括 SAX、XML Pull Parser 以及有限的 DOM Level 2 Core 支持。表 15.2 列出了 Android 平台上有助于 XML 解析的包。

你的 XML 解析实现将取决于你选择使用的解析器。回到第 6 章“管理应用程序资源”中，我们讨论了将原始 XML 资源文件包含在应用程序包中。以下是一个简单示例，演示如何加载 XML 资源文件并使用 XmlPullParser 解析它。

定义在 res/xml/my_pets.xml 文件中的 XML 资源文件内容如下：

```
<?xml version="1.0" encoding="UTF-8"?>
<!-- Our pet list -->
<pets>
<pet type="Bunny" name="Bit"/>
<pet type="Bunny" name="Nibble"/>
<pet type="Bunny" name="Stack"/>
<pet type="Bunny" name="Queue"/>
<pet type="Bunny" name="Heap"/>
<pet type="Bunny" name="Null"/>
<pet type="Fish" name="Nigiri"/>
<pet type="Fish" name="Sashimi II"/>
<pet types="Lovebird" name="Kiwi"/>
</pets>
```

### 表 15.2 重要的 XML 实用程序

| 包或类 | 用途 |
| :--- | :--- |
| android.sax.* | 用于编写标准 SAX 处理程序的框架 |
| android.util.Xml | XML 实用程序，包括 XmlPullParser 创建器 |
| org.xml.sax.* | SAX 功能（项目：http://www.saxproject.org） |
| javax.xml.* | SAX 和有限的 DOM Level 2 Core 支持 |
| org.w3c.dom | DOM Level 2 Core 的接口 |
| org.xmlpull.* | XmlPullParser 和 XMLSerializer 接口以及 SAX2 驱动程序类（项目：http://xmlpull.org） |

以下代码说明如何使用专为 XML 资源文件设计的特殊拉式解析器解析前述 XML：

```
XmlResourceParser myPets = getResources().getXml(R.xml.my_pets);
int eventType = -1;
while (eventType != XmlResourceParser.END_DOCUMENT) {
    if(eventType == XmlResourceParser.START_DOCUMENT) {
        Log.d(DEBUG_TAG, "Document Start");
    } else if(eventType == XmlResourceParser.START_TAG) {
        String strName = myPets.getName();
        if(strName.equals("pet")) {
            Log.d(DEBUG_TAG, "Found a PET");
            Log.d(DEBUG_TAG,
                "Name: " + myPets.getAttributeValue(null, "name"));
            Log.d(DEBUG_TAG,
                "Species: " + myPets.
                getAttributeValue(null, "type"));
        }
    }
    eventType = myPets.next();
}
Log.d(DEBUG_TAG, "Document End");
```

> **提示**
> 你可以查看第 6 章目录中 ResourceRoundup 项目的此解析器完整实现。

## 支持可采纳存储设备

Android Marshmallow 为设备用户引入了一项新功能，允许他们通过加密和格式化 SD 卡（通常是外部存储设备）来“采纳”该设备，使其功能就像内部存储一样。这将允许用户在内部存储和功能就像内部存储的 SD 卡之间转移其应用程序及关联的私有文件。使用此新功能时，你需要确保不要对文件路径名进行硬编码，因为当用户将你的应用程序及关联文件从一个存储设备移动到另一个存储设备时，文件路径名会动态变化。你应该使用 Context 方法来确定路径名，例如 getFilesDir() 和 getDir()。要了解有关 Android Marshmallow 此新增功能的更多信息，并查看用于确定路径名的方法列表，请参阅 http://d.android.com/preview/behavior-changes.html#behavior-adoptable-storage。

## 使用 Android 文件系统上的其他目录和文件

如果只有少量文件且希望将其存储在应用程序的私有 files 子目录中，使用 Context.openFileOutput() 和 Context.openFileInput() 方法调用非常合适，但如果你有更复杂的文件管理需求，则需要设置自己的目录结构。为此，你必须使用标准 java.io.File 类方法与 Android 文件系统进行交互。

以下代码检索 files 应用程序子目录的 File 对象，并检索该目录中所有文件名的列表：

```
import java.io.File;
...
File pathForAppFiles = getFilesDir();
String[] fileList = pathForAppFiles.list();
```

以下是在文件系统上创建文件的更通用方法。此方法适用于你有权访问的 Android 文件系统上的任何位置，而不仅仅是 files 子目录：

```
import java.io.File;
import java.io.FileOutputStream;
...
File fileDir = getFilesDir();
String strNewFileName = "myFile.dat";
String strFileContents = "Some data for our file";
File newFile = new File(fileDir, strNewFileName);
newFile.createNewFile();
```

```
FileOutputStream fo =
        new FileOutputStream(new File(getAbsolutePath()));
fo.write(strFileContents.getBytes());
fo.close();
```

你可以使用 File 对象在所需目录中管理文件并创建子目录。例如，你可能希望在“album”目录中存储“track”文件。或者，你可能希望在默认目录以外的目录中创建文件。假设你想要缓存一些数据以加快应用程序的性能以及它访问网络的频率。在这种情况下，你可能希望创建一个缓存文件。还有一个用于存储缓存文件的特殊应用程序目录。缓存文件存储在 Android 文件系统上的以下位置，可通过调用 getCacheDir() 方法检索：

```
/data/data/<package name>/cache/
```

通过调用 getExternalCacheDir() 方法找到的外部缓存目录的处理方式不同，因为其中的文件不会被自动删除。

### 警告

应用程序负责管理自己的缓存目录并将其保持在合理大小（通常建议为 1MB）。系统对缓存目录中的文件数量没有限制。当内部存储空间不足或用户卸载应用程序时，Android 文件系统会根据需要从内部缓存目录 (getCacheDir()) 删除缓存文件。

以下代码为缓存应用程序子目录获取 File 对象，在该特定目录中创建一个新文件，向文件写入一些数据，关闭文件，然后删除它：

```
File pathCacheDir = getCacheDir();
String strCacheFileName = "myCacheFile.cache";
String strFileContents = "Some data for our file";

File newCacheFile = new File(pathCacheDir, strCacheFileName);
newCacheFile.createNewFile();

FileOutputStream foCache =
        new FileOutputStream(newCacheFile.getAbsolutePath());
foCache.write(strFileContents.getBytes());
foCache.close();

newCacheFile.delete();

