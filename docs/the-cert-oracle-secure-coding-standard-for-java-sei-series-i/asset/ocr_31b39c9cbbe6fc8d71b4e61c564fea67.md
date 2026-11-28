```
// ...
String dir = null;
// only allow integer choices
int number = Integer.parseInt(System.getProperty("dir"));
switch (number) {
  case 1: {
    dir = "data1";
    break; // Option 1
  }
  case 2: {
    dir = "data2";
    break; // Option 2
  }
  default: // invalid
    break;
}
if (dir == null) {
  // handle error
}
```

This compliant solution hard codes the directories that may be listed.
This solution can quickly become unmanageable if you have many available directories.
A more scalable solution is to read all the permitted directories from a properties file into a java.util.Properties object.

# Compliant Solution (Avoid Runtime.exec())

When the task performed by executing a system command can be accomplished by some other means, it is almost always advisable to do so. This compliant solution uses the File.list() method to provide a directory listing, eliminating the possibility of command or argument injection attacks.

```
import java.io.File;

class DirList {
  public static void main(String[] args) throws Exception {
    File dir = new File(System.getProperty("dir"));
    if (!dir.isDirectory()) {
      System.out.println("Not a directory");
    } else {
      for (String file : dir.list()) {
        System.out.println(file);
      }
    }
  }
}
```