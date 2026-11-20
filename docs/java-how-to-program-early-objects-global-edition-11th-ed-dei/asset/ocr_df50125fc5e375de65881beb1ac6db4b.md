+   10. To terminate the Java DB command-line tool, type

```
exit;
```

You're now ready to execute this chapter's examples.

# 24.5.2 Creating the Chapter's Databases on macOS

After setting the JAVA_HOME environment variable, perform the following steps:

+   1. Open a Terminal, then type:

```
DERBY_HOME=/Library/Java/JavaVirtualMachines/jdk1.8.0_112/ Contents/Home/db
```

and press Enter. Then type

```
export DERBY_HOME
```

and press Enter. This specifies where Java DB is located on your Mac.

+   2. In the Terminal window, change directories to the JDK installation folder's db/ bin folder. Then, type ./setEmbeddedCP and press Enter to set the environment variables required by Java DB.

+   3. In the Terminal window, use the cd command to change to the books_examples directory. This directory contains a SQL script books.sql that builds the books database.

+   4. Execute the following command to start the command-line tool for interacting with Java DB:

```
$JAVA_HOME/db/bin/ij
```

+   5. Perform Steps 7–9 of Section 24.5.1 to create the books database.

You're now ready to execute this chapter's examples.

# 24.5.3 Creating the Chapter's Databases on Linux

After setting the JAVA_HOME environment variable, perform the following steps:

+   1. Open a shell window.

+   2. Perform the steps in Section 24.5.2, but in Step 1, set DERBY_HOME to

```
DERBY_HOME=YourLinuxJDKInstallationFolder/db
```

On our Ubuntu Linux system, this was:

```
DERBY_HOME=/usr/lib/jvm/java-7-oracle/db
```

You're now ready to execute this chapter's examples.

# 24.6 Connecting to and Querying a Database

The example of Fig. 24.23 performs a simple query on the books database that retrieves the entire Authors table and displays the data. The program illustrates connecting to the