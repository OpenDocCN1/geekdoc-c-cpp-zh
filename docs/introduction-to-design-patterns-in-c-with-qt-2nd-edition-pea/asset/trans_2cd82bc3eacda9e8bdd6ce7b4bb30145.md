

```
// callback methods from QXmlDefaultHandler
bool startElement( const QString& namespaceURI,
                   const QString& name,
                   const QString& qualifiedName,
                   const QXmlAttributes& attributes );
bool endElement( const QString& namespaceURI,
                 const QString& localName,
                 const QString& qualifiedName );
bool endDocument( );

private:
    void addCurrentToQueue( );
    AbstractFactory* m_Factory;
    QObject* m_Current;
    QQueue<QObject*> m_ObjectList;
    QStack<QObject*> m_ParentStack;
};
```

图 16.3 展示了示例中各个类之间的关系。

![](img/12fdd2321a174fc4308428425c32fe0d_526_0.png)

图 16.3 QObjectReader 及其相关类

QObjectReader 派生自 QXmlDefaultHandler，后者是 QXmlSimpleReader 的一个插件。AbstractFactory 是 QObjectReader 的一个插件。创建 QObjectReader 时，必须为其提供 ObjectFactory 或 DataObjectFactory 的具体实例。

QObjectReader 现在与其能够创建的特定对象类型完全分离。要将其与你自己的类型一起使用，只需为它们从 AbstractFactory 派生一个工厂即可。

在阅读从其构建对象的代码时（从示例 16.13 开始），请牢记示例 16.10 中的 XML 输出文件。

### 示例 16.13 src/libs/dataobjects/qobjectreader.cpp

```
[ . . . ]

bool QObjectReader::startElement( const QString&,
    const QString& elementName, const QString&,
    const QXmlAttributes& atts ) {
    if (elementName == "object") {
        if (m_Current == 0)
            m_ParentStack.push(m_Current);
        QString classname = atts.value("class");
        QString instancename = atts.value("name");
        m_Current = m_Factory->newObject(classname);
        m_Current->setObjectName(instancename);
        if (!m_ParentStack.empty()) {
            m_Current->setParent(m_ParentStack.top());
        }
        return true;
    }
    if (elementName == "property") {
        QString fieldType = atts.value("type");
        QString fieldName = atts.value("name");
        QString fieldValue = atts.value("value");
        QVariant qv = QVariant(fieldValue);
        m_Current->setProperty(fieldName.toAscii(), qv);
    }
    return true;
}
```

- 无需为未使用的参数命名。
- 如果已位于 `<object>` 内部。
- 将先前的当前对象压入栈中。
- ParentStack 的栈顶，或先前的当前对象，应为我的父对象。

当 SAX 解析器遇到 XML 元素的起始标签时，会调用 startElement()。该函数的参数包含创建对象所需的所有信息。在 startElement() 和匹配的 endElement() 之间遇到的所有其他对象都是 m_Current 的子对象。当到达 endElement() 时，对象即“完成”，如示例 16.14 所示。

### 示例 16.14 src/libs/dataobjects/qobjectreader.cpp

```
[ . . . ]
bool QObjectReader::endElement( const QString& ,
                                const QString& elementName,
                                const QString& ) {
    if (elementName == "object") {
        if (!m_ParentStack.empty())
            m_Current = m_ParentStack.pop();
        else {
            addCurrentToQueue();
        }
    }
    return true;
}
```

QObjectReader 使用抽象工厂来执行实际的对象创建。回调函数 newObject( QString className ) 创建一个可以容纳 className 中描述的所有属性的对象。ObjectFactory 为其拥有 QMetaObject 的类型创建正确类型的对象。对于其他类，它创建一个常规 QObject，但通过设置其 className 动态属性来尝试“模拟”该类型。要支持你自己的类型，可以编写一个具体的派生工厂，将正确的字符串映射到 QMetaObject。

## 16.3 外观模式

> 使用外观模式的类为子系统中的一组接口提供“统一的接口。外观定义了一个更高级别的接口，使子系统更易于[且更安全]地使用。”[Gamma95] 当类接口过于复杂，难以有效使用（因使用不当而导致难以调试的错误）或不符合你更大框架的编程风格时，应使用外观。外观的另一种用途是将使用特定库的代码与应用程序的其余部分分开，以减少库间依赖。外观是一个（或一组）具有清晰简单接口的类，它封装并隐藏了一组复杂的类和/或函数。两种密切相关的设计模式是包装器和适配器，且一种模式的某些示例可能被证明是另一种模式的示例。

许多核心 Qt 类都是围绕原生类的外观，这些原生类在不同平台上的使用方式不同，或内部实现要复杂得多。例如，QString 是围绕可增长的隐式共享字符数组的包装器。QWidget 是围绕原生小部件的包装器，而 QThread、QFile、QProcess 和 QSqlDatabase 都是围绕不同平台上实现可能差异很大的底层库的包装器。仅通过 Qt API 使用它们，你的代码即可在所有平台上运行。

从重用接口困难的类中获得的经验，可以为设计优雅、友好且实用的自有类接口提供宝贵的动力。在本示例中，我们讨论一个用于多媒体元数据系统的 Qt 包装器。

一个 **多媒体** 文件包含音频和/或视频内容：音效、音乐、图形图像、动画、电影等等。**元数据** 是描述多媒体文件的音频或视频内容的信息。元数据通常被称为标签数据，或者简称为标签。

**多媒体** 文件通常将元数据存储在包含媒体的同一文件中。媒体播放器可以使用标签信息显示当前正在播放或排队播放的选定内容的相关信息（例如，标题、艺术家、流派等）。它还可用于组织文件集合或创建播放列表。

有许多库可用于从文件中读取元数据。本书早期版本使用 `id3lib`，但该库不再受支持。现在有 `Phonon`，它是在 Qt 4.4 中添加的。`Phonon` 支持更多文件格式，但在 Windows 上与 MP3 配合使用效果不佳，并且只读取标签数据而不写回。还有 **TagLib 1.6**，这是一个类似于 `id3lib` 但支持现代文件格式，并且可在 Windows、Linux 和 Mac OS/X 上构建的库。TagLib 被许多开源工具使用，例如 Amarok 和 kid3。

我们以这种方式组织代码，以便在应用程序中轻松在 `Phonon` 和 TagLib 之间切换。图 16.4 显示了 `MetaDataLoader` 和 `MetaDataValue` 如何协同工作，在我们的应用程序和所使用的底层元数据库之间提供一个外观。如果我们想要一种在程序中动态选择其中一种的方法（可能取决于所使用的平台或文件格式），我们可以进一步将 phononmetadata 和 filetagger 打包为插件。

![](img/12fdd2321a174fc4308428425c32fe0d_530_0.png)

图 16.4 MetaDataLoader 和 MetaDataValue

MetaDataValue（如示例 16.15 所示）是用于处理元数据值的基类接口。

### 示例 16.15 src/libs/metadata/metadatavalue.h

```
[ ... ]
class METADATEXPORT MetaDataValue {
public:

	friend METADATEXPORT QTextStream& operator<< (QTextStream& os,
								 const MetaDataValue& mdv);
	friend METADATEXPORT QTextStream& operator>> (QTextStream& is,
								 MetaDataValue& mdv);
	friend METADATEXPORT QDataStream& operator<< (QDataStream& os,
								 const MetaDataValue& mdv);
	friend METADATEXPORT QDataStream& operator>> (QDataStream& is,
								 MetaDataValue& mdv);
	friend METADATEXPORT bool operator==(const MetaDataValue&v1,
										 const MetaDataValue&v1);
```


