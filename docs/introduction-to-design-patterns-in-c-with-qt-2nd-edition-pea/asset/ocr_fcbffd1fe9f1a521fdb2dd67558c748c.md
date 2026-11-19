creates the tree of objects in memory. All client code needs to do is call setContent(), which causes the input to be parsed and the tree to be generated.

Example 15.8 transforms an XML document in-place. After the tree is manipulated, it is serialized to a QTextStream, where it becomes savable and parsable again. Figure 15.4 shows the main classes used in this example.

# EXAMPLE 15.8 src/xml/domwalker/main.cpp

```
int main(int argc, char *argv) {
    QApplication app(argc, argv);
    QString filename;
    if (argc < 2) {
        cout << "Usage: " << argv[0] << " < filename.xml" << endl;
        filename = "samplefile.xml";
    }
    else {
        filename = argv[1];
    }
    QFile f(filename);
    QString errorMsg;
    int errorline, errorColumn;
    QDomDocument doc("SlackerDoc");
    bool result = doc.setContent(&f, &errorMsg,
        &errorline, &errorColumn);
    QDomNode after = doc.cloneNode(true);
    Slacker slack(doc);
    QDomNode after = slack.transform();
    cout << QString("Before: ") << before << endl;
    cout << QString("After: ") << after << endl;
    QWidget * view = twinview(before, after);
    view->show();
    app.exec();
    delete view;
}
{ ... }
```

+   1. Parse the file into a DOM tree, and store the tree in an empty doc.
+   2. Deep copy.
+   3. Send the tree to slack.
+   4. Start the visitation.