+   1 Introspect into the object via the QMetaObject.

+   2 Each property has a QMetaProperty.

To build this program, it is necessary for the project file to contain the line

```
CONFIG += qtestlib
```

The program outputs an object's state in a C++-style format:

# EXAMPLE 12.7 src/properties/output.txt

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

# 12.5 Dynamic Properties

It is possible to load and store properties in a QObject without having to define them on the class with Q_PROPERTY.

Up to this point, we have been dealing exclusively with properties that are defined with the Q_PROPERTY macro. These properties are known to the QMetaObject of that class and have a QMetaProperty defined. All objects of the same class share the same metaObject and thus have the same set of meta properties.

**Dynamic properties,** on the other hand, are acquired at runtime and are specific to the object that acquired them. In other words, two objects of the same class have the