```
int main() {
    const char* charstr = "this is one very long string "
        " so I will continue it on the next line";
    QTextStream cout(stdout);
    QString str = charstr;
    cout << str << endl;
    cout << "str << endl;
    cout << "\\nA\\tb\\c\\d" << endl;
    return 0;
}
```

1 C-style strings can be converted to qString.

Building and running this program produce the following output.

```
src/early-examples/literals> qmake -project
src/early-examples/literals> qmake
src/early-examples/literals> make
g++ -c -pipe -O2 -Wall -W -D_REENTRANT -DQT_NO_DEBUG -DQT_GUI_LIB -DQT_CORE_LIB -DQT_SHARED -I/usr/share/qt4/mkspecs/linux-g++ -I. -I/usr/include/qt4/QtCore -I/usr/include/qt4/QtCore -I/usr/include/qt4/QtGui -I/usr/include/qt4 -I. -I. -o qliterals.o qliterals.cpp
g++ -o literals qliterals.o -L/usr/lib -lQtGui -lQtCore -lpthread
src/early-examples/literals> ./literals
```

The output should look something like this:

```
this is one very long string so I will continue it on the next line
```

```
A b\c\d"
```

Notice that this program shows a way to control the lengths of lines when dealing with string literals. They can be broken at any whitespace character and are concatenated automatically using this syntax.

# 1.12.1 Exercises: Identifiers, Types, and Literals

Modify Example 1.17 so that, with a single output statement, the output becomes:

+   1. GNU stands for "GNU's Not UNIX".
+   2. Title 1 "Cat Clothing"
+      Title 2 "Dog Dancing"