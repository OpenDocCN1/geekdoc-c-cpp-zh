```
/**
 * Add an entry to the blog. This also assigns a
 * unique ID to the entry.
 */
synchronized public static void addEntry(Entry entry)
    throws IOException
{
    entry.setID(entries.size());
    // Add to beginning (latest entry first)
    entries.add(0, entry);
    DataStore.writeBlog();
}
```

```
/**
 * Output the blog entries to data store.
 */
synchronized private static void writeBlog()
    throws IOException
{
    ObjectOutputStream outobj =
        new ObjectOutputStream(
            new BufferedOutputStream(
                new FileOutputStream(dataStore)));
    outobj.writeObject(entries);
    outobj.close();
    return;
}
```

FIGURE B.1 Methods for adding an entry to a blog's internal data structure and to the copy of the blog stored on the file system.

```
/**
 * Open the data store file and input the blog entries.
 */
synchronized public static void initialize()
    throws IOException, ClassNotFoundException
{
    if (!initialized) {
        if (dataStore.exists()) {
            ObjectInputStream inobj =
                new ObjectInputStream(
                    new BufferedInputStream(
                        new FileInputStream(dataStore)));
            entries = (Vector)inobj.readObject();
            inobj.close();
        }
        else {
            entries = new Vector();
        }
        initialized = true;
    }
}
```

FIGURE B.2 Method for reading a blog's entries from the file system.