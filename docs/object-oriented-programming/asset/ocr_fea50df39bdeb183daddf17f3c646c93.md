Now, let's learn how to import packages.

# Importing Packages

Importing packages in an application allows you to take the advantages of the classes stored in packages. You can import as many packages as you need to use in an application. You can also import the user-defined packages. You can take the benefit of any package by using the import statement with the package name in a Java program. The import statement must come after the package specification, provided to using the package keyword, and before the class definition. Listing 2 shows how to import packages by using the import statement in the ImportDemo.java file (you can find the ImportDemo.java file on the CD in the code\chapter 5 folder).

# Listing 2: Using the Import Statement

```
import kogent.PackageDemo; // importing package
class ImportDemo
{
public static void main(String args[])
{
int m[]={8,5,7,6,9};
PackageDemo obj = new PackageDemo(m);
obj.arr();
}
}
```

In Listing 2, the kogent package created in Listing 1 has been imported. The ImportDemo class is then created, in which an array is first declared and initialized, and then an object of the PackageDemo class, which is imported from the kogent package, is created. Finally, the arr( ) method of the PackageDemo class is invoked to perform sorting on the array elements.

In Listing 2, some elements in the array on which sorting has to be done are passed at the time of object creation. However, the code to perform sorting has not yet been written in this listing because the code is already written in the kogent package that you have imported. By importing packages, you can simplify your work by using the code written in the classes stored in the packages. Figure 2 shows the output of Listing 2:

![](bbox=[0.3, 0.64, 0.76, 0.79])

Figure 2: Showing the Output of the ImportDemo Class