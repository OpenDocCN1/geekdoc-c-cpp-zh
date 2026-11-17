# 2.4.3 Setting Properties in Command Line

Instead of setting the properties in a build script (that's not a good practice, the best approach is a properties file), we can use the -P command-line option to add any custom property.

Then, the build script has a task that prints the value of two properties.

```
task showPropertiesTask << {
    println "Version: $version"
    println "Custom property: $customProperty"
}
```

Running the script with this command gradle -Pversion=2.3.3 -PcustomProperty=myCustomValue showPropertiesTask, we get the following output.

```
E:\JavaCodeGeeks\JCG\Gradle Properties Tutorial>gradle -Pversion=2.3.3 -PcustomProperty=myCustomValue showPropertiesTask
:showPropertiesTask
Version: 2.3.3
Custom property: myCustomValue

BUILD SUCCESSFUL

Total time: 2.67 secs
```

# 2.4.4 Setting Properties using an external file

So, we look at the optimal way to set our project properties, through an external file. The file needs to be named gradle.properties and it should be a plain text file with the name of the property and its value in the same line.

We now create a gradle-properties file in the same directory of our build.gradle file, with the following contents:

```
gradle.properties
```

```
version = 3.0
customProperty = This value is obtained from gradle.properties
```

We use our previous build script to show the properties, after running the gradle script we get the following output:

```
E:\JavaCodeGeeks\JCG\Gradle Properties Tutorial>gradle showPropertiesTask
:showPropertiesTask
Version: 3.0
Custom property: This value is obtained from gradle.properties

BUILD SUCCESSFUL

Total time: 0.943 secs
```

A useful concept, is the main Gradle directory. If we put the gradle.properties there, these properties take precedence over those that are in the project. In windows this directory is $USER_HOME/.gradle.