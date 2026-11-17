# ## 6.5 Using Gradle Wrapper

Then, after the execution of the task, two files are generated: `gradle` and `gradle.bat` in the root of the project (so refresh it to see them), that contain all the logic and configurations to run Gradle.

This new files are part of the project, so is a good practice add these files to the version control, to able team people that checkout project and build the scripts with gradle and gradlew by default if you don't customize the name) instead of theirs Gradle version.

So, to test Gradle Wrapper we add this simple task and we run with gradle instead of gradle command.

```
task helloWrapper << {
    println 'Welcome to JCG Gradle Wrapper Tutorial'
}
```

Execute this command `gradle helloWrapper` or `gradle hW` in abbreviated form on Windows command shell. This is the output:

```
C:\Users\Andres\workspaceLuna\GradlWrapperExample>gradle hW
:GradlWrapperExample:helloWrapper
Welcome to JCG Gradle Wrapper Tutorial

BUILD SUCCESSFUL

Total time: 1.445 secs
C:\Users\Andres\workspaceLuna\GradlWrapperExample>
```

This is how we can use Gradle wrapper to build projects even if other developers don't have Gradle installed.

# ## 6.6 Key Points

# ### Tips

+   * Gradle Wrapper is a good practice to standardize the builds
+   * Is a good practice too, add Gradle Wrapper in a control version system to distribute to the team
+   * distributionUrl property can used to reference a download URL in your company intranet or a custom fixed Gradle version.
+   * If you build via Gradle Wrapper, any Gradle version installed in the PC is ignored.
+   * You will save time on installing and setting Gradle in every developer's machine.

# ## 6.7 Download the Eclipse Project

This was an example of Gradle Wrapper.

# ### Download

You can download the full source code of this example here: Gradle Wrapper Project