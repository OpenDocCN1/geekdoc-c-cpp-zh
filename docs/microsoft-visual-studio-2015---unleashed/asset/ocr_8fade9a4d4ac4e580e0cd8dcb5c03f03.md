2. Inside the command prompt, type the following to do a global install of Ionic on your machine.

```
npm install -g ionic
```

3. Next, create a new project based on the tabs Ionic template.
Make sure you first use the command prompt to navigate to a folder where you want the application created. Then type the following to create a new Cordova tabs project with Ionic.

```
ionic start yourAppName tabs
```

4. Launch Visual Studio and create a new Cordova project based on JavaScript (using the blank template).

5. We now walk through a series of steps to align the Ionic template structure to structure defined in Visual Studio. Start by first creating a folder called `lib` in the `www/scripts` directory.

6. In File Explorer, navigate to the Ionic generated tabs project created earlier. Copy the `ionic` folder from `www/lib/` to the new `www/scripts/lib` directory just created. This folder includes Ionic and Angular.

If you use the file system to copy and paste, be sure to use the Solution Explorer toolbar to show all files, find the `ionic` folder, right-click, and choose Include in Project.

7. Copy the application code (written for AngularJS) from the Ionic tabs template project directory (`www/js`). Paste these three files (`app.js`, `controller.js`, and `services.js`) into the root of the `www/scripts` directory of your project.

You can delete the `index.js` file in the `scripts` directory. This sample will rely on AngularJS, so this file is not needed.

8. The Ionic template uses the AngularJS routing system for page navigation. This navigation is based on page templates (more on this to come). From the Ionic generated project, copy the `www/templates` folder and paste it into the `www` folder of the Cordova app.

9. The Ionic template includes a working shell for the application inside the file `index.html`. This file loads all of Ionic, the CSS, AngularJS, and more. Copy this page from the `www` folder in the Ionic template and overwrite `www/index.html` inside the Visual Studio Cordova sample.

10. Finally, open the newly pasted `index.html` file in Visual Studio.
There are a number of references here you now have to edit to point to the new directory structure in Visual Studio. Figure 25.15 shows the modifications. (Modified lines are highlighted with the bookmark icon.)
You can also see Solution Explorer, which includes the new directories and files for the project.