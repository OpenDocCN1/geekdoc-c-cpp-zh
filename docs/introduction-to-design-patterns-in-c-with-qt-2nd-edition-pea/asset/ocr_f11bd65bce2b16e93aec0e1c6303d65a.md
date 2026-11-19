```
for(int i = 0; i < cats.size(); ++i)
    cout << *n["t"] << i << " " << *cats.at(i);
    cout << *n["t]-1] << None of these"t::; << flush;
    idx = cin.readLine().toInt(&ok);
    if(ok) {
        retval << str.setNum(idx);
        break;
    }
}
return retval;
}
[ . . . ]
```

```
void enterData(Library& lib) {
    QString typestr;
    while(1) {
        cout << "Library item type: " << flush;
        typestr = cin.readLine();
        if(not TYPES.contains(typestr)) {
            cout << "Please enter one of the following types:\n"
                 << TYPES.join(", ") << endl;
            continue;
        }
        break;
    }
    QStringList objdata;
    switch (TYPES.indexOf(typestr)) {
    case BOOK: objdata = promptBook();
        break;
    case REFERENCEBOOK: objdata = promptReferenceBook();
        break;
    [ . . . ]
    default:
        qDebug() << "Bad type in enterData()";
    }
    objdata.prepend(typestr);
    add(lib, objdata);
}
```