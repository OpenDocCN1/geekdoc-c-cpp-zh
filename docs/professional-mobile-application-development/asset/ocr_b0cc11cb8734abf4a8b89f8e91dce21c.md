# Basic UI

It is out of the scope of this book to discuss developing a BlackBerry UI with Java in depth, but it's important to note the basics. The UI for a BlackBerry app is created entirely through code. The BlackBerry UI API follows a field/layout manager/screen model:

+   > Screens: Only one screen is active per application. Layout Managers are added to screens. Delegate functionality such as menu options are also handled at the screen level.

+   > Layout Managers: Layout Managers are a logical grouping of fields that can be used to arrange fields on the screen. Vertical Field Managers, Horizontal Field Managers, Flow Field Managers, and Dialog Field Managers are Layout Managers that you can use. It's also important to note that Layout Managers can be contained within another Layout Manager.

+   > Fields: Fields are the building blocks of the UI. Fields are controls such as Buttons and Labels. Every field that you add to your app must belong to a Layout Manager.

# Java Micro Edition

BlackBerry applications run within the Java Micro Edition (Java ME, formerly called J2ME). Java ME is a subset of the Java Standard Edition (Java SE) and is very similar to the Java SE, except you may find yourself hunting for objects that do not exist. The Java ME is a trimmed-down version, and is missing some utilities that you may use often in the Java SE. We have found functions revolving around strings and dates to be stripped to the bare bones, and missing a great deal of useful functionality, so be aware of this when you dive into creating a BlackBerry app with Java.

# Implementing the Derby App with BlackBerry for Java

The idea of the Derby App is to build the same app over all of the mobile platforms covered in this book. The BlackBerry Java version is very similar to the other versions that you have built thus far or will build in future chapters.

The requirements are to list the roster from the Lansing Derby Vixens roller derby team as the primary function, and then list the other roller derby teams in the world with the ability to see their team rosters.

# User Interface

Keeping the user interface abstracted from the business logic is easier said than done when developing BlackBerry apps. Because the UI is generated with code, you will need to think about how you want to abstract your UI as your application grows. For the Derby App, we decided to keep things simple and create one screen that would render both the rosters as well as the leagues and teams, as shown in Figure 9-13.

![](bbox=[0.605, 0.525, 0.935, 0.915])

FIGURE 9-13: BlackBerry Java Derby Vixens app