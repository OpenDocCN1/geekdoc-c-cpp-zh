application, unit tests, or any other commands you need executed to run your application.

+   ▶ WebRoot—Indicates the root of the webserver; by default, this is wwwroot.

+   ▶ Scripts—Allows you to run scripts when the project is built. This includes events for pre-build, post-build, pre-pack, post-pack, and more. These events are used by tools such as NPM and Gulp to install client-side packages and execute tasks to prepare these scripts for release.

+   ▶ Exclude—Used to indicate folders for the compiler to ignore when building your application.

Let's look at an example of adding a package dependency to project.json. We start with the default ASP.NET 5 Web Site template. In this case, however, we are going to configure project.json to only support DNX Core 5. The following walks you through this process:

+   1. Create a new web application based on the ASP.NET 5 Web Site template. You can run the application and click around to see how things work by default (including registering as a new user).

+   2. Inside Solution Explorer, expand the References node and both the DNX 4.5.1 and DNX Core 5.0 folders. Notice that both contain similar references. These are the ones defined at the top of project.json in the Dependencies section.

However, notice that the core reference does not include the system references. That is because the core framework is modular and only needs the portions required for your site. Should you need something inside those frameworks, you would add just it specifically (instead of adding the full framework).

+   3. Open the project.json file. Find the Frameworks section and remove the dnx451 reference. Save the file; when you do, notice the References node in Solution Explorer. It should now include the text (Restoring . . . ). You will see this a lot as edits to project.json kick off NuGet to update your package. Figure 17.5 shows an example.