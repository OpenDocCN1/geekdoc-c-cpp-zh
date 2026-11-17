![](bbox=[0.27, 0.09, 0.78, 0.51])

# Figure 1.3: Path Variable Configuration

To verify that Gradle was successfully installed, go to the console (cmd shell) and run this command: `gradle -v`

```
C:\Users\Andres>gradle -v
****************************************************************
Gradle 2.3
****************************************************************
Build time:   2015-02-16 05:09:33 UTC
Build number: none
Revision:     586be27bf26e3df1ee7676d1f2a3afd9157341274
Groovy:       2.3.9
Ant:          Apache Ant(TM) version 1.9.3 compiled on December 23 2013
JVM:          1.7.0_67 (Oracle Corporation 24.65-b04)
OS:           Windows 8.1 6.3 amd64
```

# 1.5 Hello World! Gradle

The Gradle's starting point is the build.gradle file. Any task or project starts with this script. With the default naming convention, this file is called, but we can define any name to our build gradle scripts.

In the example, the first task of gradle is called helloWorld, with using Groovy language we call the Java's method System.out.println with the Groovy's shorter equivalent println to print a short message in console.