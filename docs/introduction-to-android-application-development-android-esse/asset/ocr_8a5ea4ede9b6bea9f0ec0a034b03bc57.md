![](bbox=[0.17, 0.1, 0.86, 0.49])

Figure E.10 Here is the SimpleGradleBuild project hierarchy with free/ and paid/ directories in the app/src/ folder for managing different productFlavors (left), and the app/build/outputs/apk/ folder that shows the created APK files after building the project and how to switch between Build Variants (right).

The result of building different APK variants is shown in Figure E.11.The freeDebug build variant is running on the left on an emulator, and the build process determined the appropriate layout and string file for displaying the text “Hello free world.” The paidDebug build variant is running on the right on an emulator, and the build process determined the appropriate layout and string file for displaying the text “Hello paid world!”

# Running Different Gradle Build Tasks

Android Studio provides a number of different Gradle build tasks that you can execute on your project to verify if the project, its modules, and its source files have been configured properly. Figure E.12 shows the install tasks that you have available for the app module. These tasks are specific to the configuration of your project.

You can run these Gradle build tasks by double-clicking a task. You will then see Android Studio executing the task and the results will be displayed similar to what is seen in Figure E.13, where the results of executing the androidDependencies task are listed in the android folder of the SimpleGradleBuild.