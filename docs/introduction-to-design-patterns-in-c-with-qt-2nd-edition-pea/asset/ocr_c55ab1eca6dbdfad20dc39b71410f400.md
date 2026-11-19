Whenever the Shell outputs anything, Qconsole sends it to the QTextEdit. Whenever the user presses the Enter key, Qconsole grabs any text that is in the QLineEdit and sends it to the Shell, which interprets it as a command, as shown in Example 17.8.

# EXAMPLE 17.8 src/qconsole/qconsole/qconsole.cpp

```
[...]
void Qconsole::showOutput() {
    QByteArray bytes = m_Shell->readAllStandardOutput();
    QStringList lines = QString(bytes).split("\n");
    foreach (QString line, lines) {
        m_Log->append(line);
    }
}

void Qconsole::execute() {
    QString cmdStr = m_InputArea->text() + "\n";
    m_InputArea->setText("");
    m_Log->append(cmdStr);
    QByteArray bytes = cmdStr.toUtf8();
    m_Shell->write(bytes);
}
}
```

+   1. A slot that gets called whenever input is ready
+   2. 8-bit Unicode Transformation Format
+   3. Send the data into the stdin stream of the Shell child process

Example 17.9 shows the client code that launches this application.

# EXAMPLE 17.9 src/qconsole/qconsole/qconsole.cpp

```
[...]
#include <QApplication>

int main(int argc, char* argv[]) {
    QApplication app(argc, argv);
    Qconsole qon;
    qon.show();
    return app.exec();
}
```