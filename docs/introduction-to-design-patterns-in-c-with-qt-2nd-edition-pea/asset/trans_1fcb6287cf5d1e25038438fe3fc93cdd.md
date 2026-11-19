

QVariant 是所有基本类型和所有允许的 Q_PROPERTY 类型的联合体包装器。你可以创建一个 QVariant 作为另一个类型值的包装器。QVariant 会记住其类型，并具有获取和设置其值的成员函数。QVariant 具有用于数据转换和有效性检查的丰富接口。特别是，有一个 toString() 函数，可为许多支持的类型返回 QString 表示形式。该类大大简化了属性接口。

示例 12.5 展示了如何通过直接的 getter 和 setter，或通过间接的 property() 和 setProperty() 方法来获取和设置相同的属性值。

## 示例 12.5 src/properties/testcustomerprops.cpp

```
[ . . . . . . ]

#include "customer-props.h"
void TestCustomerProps::test() {
    Customer cust;
    cust.setObjectName("Customer");        1
    cust.setName("Falafel Pita");          2
    cust.setAddress("41 Temple Street; Boston, MA; 02114");
    cust.setPhone("617-555-1212");
    cust.setType("Government");            3
    QCOMPARE(cust.getType(), Customer::Government); 4
    QString originalid = "834";            5
    cust.setId(originalid);
    QVariant v = cust.property("id");      6
    QString str = v.toString();
    QCOMPARE(originalid, str);
    QDate date(2003, 7, 15);
    cust.setProperty("dateEstablished", QVariant(date)); 7
    QDate anotherDate = cust.getDateEstablished();      8
    QEXPECT_FAIL("", "These are different dates", Continue);
    QCOMPARE(date, anotherDate);
    cust.setId(QString("anotherId"));
    qDebug() << objToString(cust);
    cust.setType(Customer::Educational);
    qDebug() << " Educational" << cust.getType();
    cust.setType("BogusType");
}
qDebug() << " Bogus= " << cust.getType();
return;
}

QTEST_MAIN(TestCustomerProps)
```

*在 C 和 C++ 中，联合体是一种结构体，可以声明两个或多个备选数据成员，这些成员分配在同一地址。这意味着联合体只会占用足够容纳所声明的最大数据成员的内存。实例化时，联合体只能为所声明的成员之一存储一个值。

*有关更多详细信息，请参见 QVariant::canConvert()。

- QObject 函数调用。
- 设置一些简单属性。
- 将枚举属性设置为字符串。
- 与枚举值进行比较。
- 设置字符串属性。
- 通过 QObject 基类方法将其作为 QVariant 获取。
- 设置日期属性，封装在 QVariant 中。
- 日期通过类型特定的 getter 返回。

示例 12.6 显示了一个反射式 objToString() 方法，它适用于任何定义了 Qt 属性的类。它通过以类似于 java.lang.reflect 接口的方式迭代索引的 property() 值来工作。只有可以转换为 QVariant::String 的变体类型才会被打印。

## 示例 12.6 src/properties/testcustomerprops.cpp

```
< . . . >
QString objToString(const QObject* obj) {
    QStringList result;
    const QMetaObject* meta = obj->metaObject();
    result += QString("class %1 : public %2 (")
        .arg(meta->className())
        .arg(meta->superClass()->className());
    for (int i = 0; i < meta->propertyCount(); ++i) {
        const QMetaProperty qmp = meta->property(i);
        QVariant value = obj->property(qmp.name());
        if (value.canConvert(QVariant::String)) {
            result += QString(" %1 %2 = %3,")
                .arg(qmp.typeName())
                .arg(qmp.name())
                .arg(value.toString());
        }
    }
    result += ");";
    return result.join("\n");
}
```

- 通过 QMetaObject 对对象进行内省。
- 每个属性都有一个 QMetaProperty。

要构建此程序，项目文件必须包含以下行

```
CONFIG += qtestlib
```

该程序以 C++ 风格格式输出对象的状态：

## 示例 12.7 src/properties/output.txt

```
************ Start testing of TestCustomerProps ************
Config: Using QTest library 4.6.2, Qt 4.6.2
PASS : TestCustomerProps::initTestCase()
PASS : TestCustomerProps::initTestCase()
QDEBUG : TestCustomerProps::test() "Class CustProps : public QObject {
QString objectName = Customer;
QString id = anotherId;
QString name = Falafel Pita;
QString address = 41 Temple Street; Boston, MA; 02114;
QString phone = 617-555-1212;
QDate dateEstablished = 2003-07-15;
CustomerType type = 3
};"
QDEBUG : TestCustomerProps::test() Educational= 2
QDEBUG : TestCustomerProps::test() Bogus= -1
PASS : TestCustomerProps::test()
PASS : TestCustomerProps::cleanupTestCase()
Totals: 3 passed, 0 failed, 0 skipped
************ Finished testing of TestCustomerProps ************
```

## 12.5 动态属性

可以在 QObject 中加载和存储属性，而无需使用 Q_PROPERTY 在类中定义它们。

到目前为止，我们一直专门处理使用 Q_PROPERTY 宏定义的属性。这些属性为该类的 QMetaObject 所知，并定义了 QMetaProperty。同一类的所有对象共享相同的 metaObject，因此具有相同的元属性集。

**动态属性，** 另一方面，是在运行时获取的，并且特定于获取它们的对象。换句话说，同一类的两个对象具有相同的元属性列表，但它们可以具有不同的动态属性列表。在示例 12.8 中，我们定义了一个带有单个 `Q_PROPERTY` 的类，我们将其命名为 `someString`。

## 示例 12.8 src/properties/dynamic/dynoprops.h

```
[ ... ]
class DynoProps : public QObject {
    Q_OBJECT
    Q_PROPERTY(QString someString READ someString WRITE setSomeString);
public:
    friend QDataStream& operator<<(QDataStream& os, const DynoProps& dp);
    friend QDataStream& operator>>(QDataStream& is, DynoProps& dp);
    QString someString() { return m_someString; }
    void setSomeString(QString ss) { m_someString = ss; }
    QVariant propsInventory();
private:
    QString m_someString;
};
[ ... ]
```

在示例 12.9 中，`propsInventory()` 的实现展示了一种显示固定属性和动态属性的方法。固定属性的列表来自 `QMetaObject`。你可以使用 `QMetaProperty::read()` 或 `QObject::property()` 访问属性值。`propertyCount()` 函数为遍历 `QMetaProperty` 列表设置了限制。动态属性 *不* 为 `QMetaObject` 所知。相反，你必须使用 `QObject` 方法。你可以遍历 `QObject::dynamicPropertyNames()` 返回的 `QList` 以获取名称列表，并使用 `QObject::property()` 获取值。

## 示例 12.9 src/properties/dynamic/dynoprops.cpp

```
[ ... ]
QVariant DynoProps::propsInventory() {
    static const QMetaObject* meta = metaObject();
    QStringList res;
    res << "Fixed Properties:";
    QString propdata;
    for(int i = 0; i < meta->propertyCount(); ++i) {
        res << QString("%1\t%2").arg(QString(meta->property(i).name()))
            .arg(meta->property(i).read(this).toString());
    }

    res << "Dynamic Properties:";
    foreach (QByteArray dpname, dynamicPropertyNames()) {
        res << QString("%1=%2").arg(QString(dpname))
            .arg(property(dpname).toString());
    }

    return res.join("\n");
}
```

1 此处也可以使用 property(propName)。

除了访问它们略显笨拙之外，动态属性的使用方式与固定属性大致相同；例如，它们可以被序列化。示例 12.10 显示了两个序列化运算符的实现。我们采用了与 propsInventory() 函数中使用的类似的序列化技术。

## 示例 12.10 src/properties/dynamic/dynoprops.cpp

```
[ ... ... ]
QDataStream& operator<< (QDataStream& os, const DynoProps& dp) {
    static const QMetaObject* meta = dp.metaObject();
    for(int i = 0; i < meta->propertyCount(); ++i) {
        const char* name = meta->property(i).name();
        os << QString::fromLocal8Bit(name)
           << dp.property(name);
    }

    qint32 N(dp.dynamicPropertyNames().count());
    os << N;
    foreach (QByteArray propname, dp.dynamicPropertyNames()) {
        os << QString::fromLocal8Bit(propname) << dp.property(propname);
    }
    return os;
}

QDataStream& operator>> (QDataStream& is, DynoProps& dp) {
    static const QMetaObject* meta = dp.metaObject();
    QVariant propname;
    QVariant propv;
    int propcount(meta->propertyCount());
    for(int i = 0; i < propcount; ++i) {
        is >> propname;
```

