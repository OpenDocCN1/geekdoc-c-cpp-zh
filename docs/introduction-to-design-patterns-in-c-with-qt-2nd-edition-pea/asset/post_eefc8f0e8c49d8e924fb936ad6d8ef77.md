
QVariant is a union wrapper for all the basic types and all permitted Q_PROPERTY types. You can create a QVariant as a wrapper around another typed value. A QVariant remembers its type and has member functions for getting and setting its value. QVariant has a rich interface for data conversion and validity checking. In particular, there is a toString() function that returns a QString representation for many of its supported types. This class greatly simplifies the property interface.

Example 12.5 shows how you can get and set the same property values via the direct getters and setters, or via the indirect property() and setProperty() methods.

## EXAMPLE 12.5 src/properties/testcustomerprops.cpp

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

*In C and C++, a union is a struct that can declare two or more alternative data members to be allocated at the same address. This means that the union will occupy only enough memory to accommodate the largest of the declared data members. When instantiated, a union can store a value for only one of the declared members.

*See QVariant::canConvert() for more details.

- QObject function call.
- Setting some simple properties.
- Setting enum property as a string.
- Comparing to enum value.
- Setting a string property.
- Getting it back as a QVariant through the QObject base class method.
- Setting date properties, wrapped in QVariants.
- The date comes back through the type-specific getter.

Example 12.6 shows a reflective objToString() method that works on any class with Qt properties defined. It works by iterating through the indexed property() values in a way that is comparable to the java.lang.reflect interface. Only the variant types that canConvert<QVariant::String>() will be printed.

## EXAMPLE 12.6 src/properties/testcustomerprops.cpp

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

- Introspect into the object via the QMetaObject.
- Each property has a QMetaProperty.

To build this program, it is necessary for the project file to contain the line

```
CONFIG += qtestlib
```

The program outputs an object's state in a C++-style format:

## EXAMPLE 12.7 src/properties/output.txt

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

## 12.5 Dynamic Properties

It is possible to load and store properties in a QObject without having to define them on the class with Q_PROPERTY.

Up to this point, we have been dealing exclusively with properties that are defined with the Q_PROPERTY macro. These properties are known to the QMetaObject of that class and have a QMetaProperty defined. All objects of the same class share the same metaObject and thus have the same set of meta properties.

**Dynamic properties,** on the other hand, are acquired at runtime and are specific to the object that acquired them. In other words, two objects of the same class have the same meta property list, but they can have different lists of dynamic properties. In Example 12.8, we define a class with a single `Q_PROPERTY`, which we name `someString`.

## EXAMPLE 12.8 src/properties/dynamic/dynoprops.h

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

In Example 12.9, the implementation of `propsInventory()` shows a way to display fixed and dynamic properties. The list of the fixed properties comes from the `QMetaObject`. You can access property values using `QMetaProperty::read()` or `QObject::property()`. The `propertyCount()` function sets a limit for iteration through the `QMetaProperty` list. The dynamic properties are *not* known by the `QMetaObject`. Instead, you must use `QObject` methods. You can iterate through the `QList` returned by `QObject::dynamicPropertyNames()` for the list of names and use `QObject::property()` to obtain values.

## EXAMPLE 12.9 src/properties/dynamic/dynoprops.cpp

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

1 We could also use property(propName) here.

Aside from the slight awkwardness of accessing them, dynamic properties can be used in much the same way as fixed properties; for example, they can be serialized. The implementations of the two serialization operators are shown in Example 12.10. We employ a similar technique for serialization that we used for the propsInventory() function.

## EXAMPLE 12.10 src/properties/dynamic/dynoprops.cpp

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
