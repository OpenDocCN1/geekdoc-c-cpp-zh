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

[ . . . ]

Figure 16.3 shows the relationships between the various classes in the example.

![](bbox=[0.22, 0.5, 0.8, 0.74])

FIGURE 16.3 QObjectReader and Its Related Classes

QObjectReader is derived from QXmlDefaultHandler, which is a plugin for the QXmlSimpleReader. AbstractFactory is a plugin for QObjectReader. When you create a QObjectReader, you must supply it with a concrete instance of ObjectFactory or DataObjectFactory.