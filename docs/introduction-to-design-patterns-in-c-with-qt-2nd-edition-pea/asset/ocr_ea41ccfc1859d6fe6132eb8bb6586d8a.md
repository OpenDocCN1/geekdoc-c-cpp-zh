```
public slots:
    void execute();
    void showOutput();
private:
    QTextEdit* m_Log;
    QLineEdit* m_InputArea;
    QProcess* m_Shell;
};
[ . . . ]
```

Example 17.7 shows how the constructor establishes the structure of Qconsole and the important connections between its components.

# EXAMPLE 17.7 src/qconsole/qconsole1/qconsole.cpp

```
{ . . . }

Qconsole::Qconsole() {
    m_Log = new QTextEdit();
    m_Log->setReadOnly(true);
    setCentralWidget(m_Log);

    m_InputArea = new QLineEdit();
    QDockWidget* qdw = new QDockWidget("Type commands here*");
    qdw->setWidget(m_InputArea);
    addDockWidget(Qt::BottomDockWidgetArea, qdw);
    connect(m_InputArea, SIGNAL(returnPressed()),
            this, SLOT(execute()));

    m_Shell = new QProcess(this);
    m_Shell->setReadChannelMode(QProcess::MergedChannels);
    connect(m_Shell, SIGNAL(readyReadStandardOutput()),
            this, SLOT(showOutput()));
}

#ifdef Q_OS_WIN
    m_Shell->start("cmd*", QStringList(), QIODevice::ReadWrite);
#else
    m_Shell->start("bash", QStringList("-i*"), QIODevice::ReadWrite);
#endif

}
```

+   1 Merge stdout and stderr.
+   2 Run bash in interactive mode.