```
void processFile(QString filename, bool verbose) {
    if (verbose)
        qDebug() << QString("Do something chatty with %1.")
                 .arg(filename);
    else
        qDebug() << filename;
}
```

```
void runTestOnly(QStringList & listOfFiles, bool verbose) {
    foreach (const QString &current, listOfFiles) {
        processFile(current, verbose);
    }
}
```

```
int main( int argc, char * argv[] ) {
    ArgumentList al(argc, argv);                                            1
    QString appname = al.takeFirst();                                       2
    qDebug() << "Running " << appname;
    bool verbose = al.getSwitch("-v");                                      3
    bool testing = al.getSwitch("-t");
    if (testing) {                                                          4
        runTestOnly(al, verbose);
        return 0;
    } else {
        qDebug() << "This Is Not A Test";
    }
}
```

+   1 Instantinate the ArgumentList with command-line args.
+   2 Inherited from QStringList—first item in the list is the name of the executable.
+   3 Now all switches have been removed from the list. Only filenames remain.
+   4 ArgumentList can be used in place of QStringList.

Following are some sample outputs from running the program in Example 6.28:

```
src/derivation/argumentlist> ./argumentlist
Running "./argumentlist"
This Is Not A Test
src/derivation/argumentlist> ./argumentlist item1 "item2 item3" item4 item5
Running "./argumentlist"
This Is Not A Test
src/derivation/argumentlist> ./argumentlist -v -t "foo bar" 123 spacel *1 l*
```