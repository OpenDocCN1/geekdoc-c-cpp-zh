
```java
import java.io.*;

/*
 * This class uses synchronized class methods to synchronize thread
 * access to a file containing a counter.
 */
public class CounterFile
{
    private static final String filename = new String("count.dat");

    /* Increment the counter, creating a file if it does not exist */
    synchronized public static void incr()
    throws IOException
    {
        int count;        // Value stored in file

        // Create File object associated with the count file
        File countFile = new File(filename);

        // Get count from file if it exists, and use default value 0 o.w.
        count = readCount(countFile);
        // Update the count and output it to the file
        count++;
        writeCount(countFile, count);
    }

    /** Return current value of the counter and reset to 0 */
    synchronized public static int readAndReset()
    throws IOException
    {
        int count;        // Value stored in file

        // Create File object associated with the count file
        File countFile = new File(filename);

        // Get count from file if it exists, and use default value 0 o.w.
        count = readCount(countFile);

        // Output reset value to the file
        writeCount(countFile, 0);

        // Return the count read from the file
        return count;
    }
}
```

FIGURE 6.31 First portion of CounterFile class providing synchronized access to a shared file.

```java
/** Create output stream for countFile and output count. */
private static void writeCount(File countFile, int count)
    throws IOException
{
    DataOutputStream outstream =
        new DataOutputStream(new FileOutputStream(countFile));
    outstream.writeInt(count);
    outstream.close();
}
/** Input count from file, returning 0 if file does not exist */
private static int readCount(File countFile)
    throws IOException
{
    int count = 0; // Default value if file does not exist
    if (countFile.exists()) {
        DataInputStream instream =
            new DataInputStream(new FileInputStream(countFile));
        count = instream.readInt();
        instream.close();
    }
    return count;
}
```

FIGURE 6.32 Second part of CounterFile class providing synchronized access to a shared file.

```java
// Obtain a PrintWriter object for creating the body
// of the response
PrintWriter servletOut = response.getWriter();

// Increment the number of visits to the URL for this servlet
CounterFile.incr();
```

FIGURE 6.33 Portion of CounterWriter servlet for incrementing visit count. HTML output is the same as that of ServletHello.

```java
// Obtain a PrintWriter object for creating the body
// of the response
PrintWriter servletOut = response.getWriter();

// Compute the number of visits to the URL for this servlet
visits = CounterFile.readAndReset();
```

FIGURE 6.34 Portion of CounterReader servlet for displaying and resetting visit count. HTML output is the same as that of HelloCounter.

that "collapse" related sequences of accesses to the shared resource so that the sequence cannot be interrupted. However, beware: once an application has two or more locks, it is possible to reach a state in which there are two threads, each holding a lock for which the other is waiting. The threads are then said to be deadlocked, and typically neither will complete execution. Deadlock is often reasonably easy to avoid if you are aware of the possibility. A general discussion of deadlock avoidance is beyond the scope of this book; refer to a typical operating systems textbook for details.

### 6.11.6 Summary and Concluding Remarks

We have examined some of the key issues that can arise from concurrency in web servers and have presented Java-based solutions to these problems. However, as you have probably realized by now, correctly handling concurrency issues in complex applications can be difficult. The good news is that the primary shared resource in most web-based systems is a database, and database management systems typically provide facilities such as table locking and transaction management that can be used to manage concurrency. How to use these facilities is outside the scope of this text, but details are provided in standard database textbooks. The techniques outlined in this section should go a long way toward handling most other concurrency issues, which are often simpler than those arising in databases.

Java does provide several other synchronization features as well, including the application of the synchronized keyword to blocks of code rather than methods, as well as the methods wait(), notify(), and notifyAll(). These synchronization features are usually not needed within servlets and are therefore not covered here. See the Java API documentation [SUN-J2SE-1.4.2] for information on these methods, and the Java language reference [SUN-JLS-2] for information on block-level code synchronization.

## 6.12 Case Study

We're ready now to develop server-side code for our blogging application, which will finally give us a functional system (although it could have some problems with XML special characters; we'll solve these problems in the next chapter).

Recall that the blogging application has two forms, one for logging in (Figure 2.28 is an unstyled version of this form) and one for previewing/adding an entry to the blog (Figure 2.30). We will write servlets Login and AddOrPreview to handle the form data from each of these forms. We will also write a third servlet, ViewBlog, that generates the HTML document representing the main (view-blog) page (Figure 1.12). This servlet will receive requests when the user clicks on any of the navigation links on the right side of the view-blog page. Also, after the AddOrPreview servlet adds an entry to the blog, it will redirect the request to ViewBlog (by calling sendRedirect()). The browser will then send a request to ViewBlog and display the response received from this servlet. Thus, if the user adds an entry (via a request to AddOrPreview) and then clicks the browser Refresh button, the refresh request will be sent to ViewBlog, not AddOrPreview. If we did not use the redirect but instead had AddOrPreview generate the view-blog page directly, clicking Refresh would resend the add-entry form data to AddOrPreview, which could produce an unwanted duplicate blog entry.

In addition to the three servlets, we will write some support classes. First, the Entry class represents a single blog entry. The constructor for this class is

```java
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

- void initialize(): must be called before any other methods are called. If called more than once, calls after the first have no effect.
- java.util.Vector getEntries(int month, int year): returns a vector of all Entry objects created during the specified month and year. The entries appear in the vector in reverse chronological order (most recent first).
- java.util.Vector getAllMonths(): returns a vector of Calendar objects, one for each month for which there is a blog entry. The objects appear in the vector in chronological order.
- void addEntry(Entry entry): adds entry to the blog data. This method also sets the entryID variable of entry to a unique value.
- Entry getEntry(int entryID): return the Entry that has the given entryID, or null if there is no such object.
- void updateEntry(Entry entry): called to notify the data store that entry has been modified.

The getEntry() and updateEntry() methods are not used in our implementation of the blogging application, but would be useful if the application were extended with, say, the ability to edit an entry. One possible implementation of the first four methods of DataStore, based on object serialization, is discussed in Appendix B.

The final support class is PlayBlog, which generates the actual HTML for the view-blog and preview pages. This class has a single public method display(). As shown
