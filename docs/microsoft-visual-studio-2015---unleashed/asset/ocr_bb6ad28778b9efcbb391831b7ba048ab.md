actual site.

# wwwroot and Other Significant Directories

An ASP.NET website groups files using conventions and “special” directories (as shown in Figure 17.3). The regular folders such as Controllers, Models, and Views allow you to easily organize your code. The special directories represent a convention on how ASP.NET works and where it stores required items that are outside your project code.

One such directory is wwwroot, which is new to ASP.NET 5. It represents the actual root of your site as in http://mydomain/. It is used for the static files in your project, such as images, style sheets, JavaScript files, and the like. Putting static files in this common location makes referencing them easier; it also allows ASP.NET to serve these static files directly to clients (knowing it does not need to process or compile them).

The wwwroot of the default ASP.NET 5 Web Site template already contains your style sheet (css/site.css) as well as key client-side JavaScript frameworks such as Bootstrap and jQuery in the lib folder (placed there at compile time by a Gulp task). Other items will end up in the wwwroot folder, too. This includes processed CSS files, minified JavaScript, optimized images, compiled TypeScript to JavaScript, and more. Typically, the source for these items sits outside of wwwroot while you create, edit, and refine them. You then write tasks (using tools like Gulp, as you will see shortly) to process or compile these files and put the results in the wwwroot for serving to clients.

For example, you may have a JavaScript library that you have written yourself for your specific website. You would keep that code outside of the wwwroot while you work to edit and refine it over time. When it is time to run (or release) the code, you would want to optimize it for faster processing through a process called minifying. This takes the JavaScript file and removes whitespace (among other things) to make it process much faster. To do so, you would write a Gulp task to tell it to minify your code at compile time and push the results to wwwroot.

ASP.NET includes a number of special folders like wwwroot. The following provides a reference for the many directories that are used as convention to define an ASP.NET website:

+   ▶ **Properties**—Used to define settings and properties for your application. This folder contains a class, AppSettings. Here you can define properties that are useful across your site.

+   ▶ **References**—Controls the other .NET libraries referenced by your application. By default, the ASP.NET 5 templates reference both the full DNX and the DNX Core. References are typically managed through NuGet but could also be a project specific reference or a connected service reference.

+   ▶ **wwwroot**—The root of your website. Used for containing and serving up static files. (See earlier discussion.)

+   ▶ **Dependencies**—Groups the client-side libraries that your application depends on and their build tasks. These dependencies are managed in the bower.json configuration file; the tasks are managed in the Task Runner Explorer. See the upcoming section, “ASP.NET 5