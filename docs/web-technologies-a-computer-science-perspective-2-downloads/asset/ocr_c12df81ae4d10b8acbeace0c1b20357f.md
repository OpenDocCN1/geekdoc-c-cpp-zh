In addition to the three servlets, we will write some support classes. First, the Entry class represents a single blog entry. The constructor for this class is

```
Entry(String rawTitle, String rawText) {
    this.entryID = -1; // Valid ID assigned when stored
    this.rawTitle = rawTitle;
    this.cookedTitle = cookTitle(rawTitle);
    this.rawText = rawText;
    this.cookedText = cookText(rawText);
    this.createDateTime = Calendar.getInstance();
}
```

As shown, this constructor takes a blog title and body, stores both raw and cooked versions of these strings, and also stores the date and time at which the Entry instance is created (the getInstance() method of the java.util.Calendar class returns an object representing the current date and time). In this chapter, cooking the strings involves escaping all XML special characters in them by calls to WebTechUtil.escapeXML(). The entryID instance variable is discussed in the next paragraph. The remainder of this class is simply variable declarations, implementations of the cookTitle() and cookText() methods, and methods for setting/getting various instance variables. In particular, getTitle(), getText(), and getCreateDateTime() return cookedTitle, cookedText, and createDateTime, respectively.

We will rely on a DataStore class in order to store the blog information in the file system. A full implementation of this class should provide several public static methods:

+   - void initialize(): must be called before any other methods are called. If called more than once, calls after the first have no effect.
+   - java.util.Vector getEntries(int month, int year): returns a vector of all Entry objects created during the specified month and year. The entries appear in the vector in reverse chronological order (most recent first).
+   - java.util.Vector getAllMonths(): returns a vector of Calendar objects, one for each month for which there is a blog entry. The objects appear in the vector in chronological order.
+   - void addEntry(Entry entry): adds entry to the blog data. This method also sets the entryID variable of entry to a unique value.
+   - Entry getEntry(int entryID): return the Entry that has the given entryID, or null if there is no such object.
+   - void updateEntry(Entry entry): called to notify the data store that entry has been modified.

The getEntry() and updateEntry() methods are not used in our implementation of the blogging application, but would be useful if the application were extended with, say, the ability to edit an entry. One possible implementation of the first four methods of DataStore, based on object serialization, is discussed in Appendix B.

The final support class is PlayBlog, which generates the actual HTML for the view-blog and preview pages. This class has a single public method display(). As shown