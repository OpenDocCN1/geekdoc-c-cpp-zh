```
case BOOK:
    ref = new Book(objdata);
    lib.addRefItem(ref);
    break;
case REFERENCEBOOK:
    ref = new ReferenceBook(objdata);
    lib.addRefItem(ref);
    break;
    [...]
    default: qDebug() << "Bad type in add() function";
    }
}
```

You see in Example 6.39 how simple it is to save data to a file.

```
EXAMPLE 6.39 src/pointer-container/libraryClient.cpp
[ ... ]
void save(Library& lib) {
QFile outf("!libfile");
outf.open(QIODevice::WriteOnly);
QTextStream outstream(&outf);
outf << lib.toString();
outf.close();
}
```

In Example 6.40 we read data from a file, one line at a time. This approach works only if Library::toString() uses the newline character to separate one object's data from the next.

```
EXAMPLE 6.40 src/pointer-container/libraryClient.cpp
[ ... ]
void read(Library& lib) {
const QString sep(":");
const int BADLIMIT(5); // max number of bad lines
QString line, type;
QStringList objdata;
QFile inf("!libfile");
inf.open(QIODevice::ReadOnly);
QTextStream instr(&inf);
int badlines(0);
```