class. We can separate the responsibilities in CCAImage into different classes and make them testable.

# Subverting Access Protection

In many OO languages newer than C++, we can use reflection and special permissions to access private variables at runtime. Although that can be handy, it is a bit of a cheat, really. It is very helpful when we want to break dependencies, but I don't like to keep tests that access private variables around in projects. That sort of subfeature really prevents a team from noticing just how bad the code is getting. It might sound kind of sadistic, but the pain that we feel working in a legacy code base can be an incredible impetus to change. We can take the sneaky way out, but unless we deal with the root causes, overly responsible classes and tangled dependencies, we are just delaying the bill. When everyone discovers just how bad the code has gotten, the costs to make it better will have gotten too ridiculous.

# The Case of the “Helpful” Language Feature

Language designers often try to make our lives easier, but they have a tough job. They have to balance ease of programming against security concerns and safety. Some features initially look like a clear “win” balancing all of these concerns well, but when we attempt to test code that uses them, we discover the cruel reality.

Here is a piece of C# code that accepts a collection of uploaded files from a web client. The code iterates through each of them and returns a list of streams associated with files that have particular characteristics.

```
public void list getKStreams(HttpFileCollection files) {
    ArrayList list = new ArrayList();
    foreach(string file name in files) {
    HttpPostedFile file = files[name];
    if (file.FileName.EndsWith(".ksr") ||
    (file.FileName.EndsWith(".txt")
    && file.ContentLength > MIN_LEN)) {
    ...
    list.Add(file.InputStream);
    }
    }
    return list;
}
```

We'd like to make some changes to this piece of code and maybe refactor it a little, but writing tests is going to be difficult. We'd like to create an HttpFileCollection object and populate it with HttpPostedFile objects, but that is