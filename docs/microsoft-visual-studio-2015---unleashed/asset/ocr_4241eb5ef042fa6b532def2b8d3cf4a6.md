![](bbox=[0.253, 0.071, 0.742, 0.463])

FIGURE 25.4 A blank Cordova application inside Solution Explorer.

# Project Folders

There are five main folders in the default project template for Cordova. Each is there to help you manage the assets that make up your app. Many of these folders can be found inside the www directory. This is the core directory that represents your application pages, styles, images, and script. The following provides an overview of each folder (as shown in Figure 25.4):

+   - **www/css**—Contains the style sheet information for your project.
+   - **www/images**—Used to house the image assets that make up your project. Like a Bootstrap web application, a Cordova app may require multiple image sizes to support multiple device sizes and orientation.
+   - **merges**—Where you put code that overrides default behavior for a specific platform. Includes a folder per specific platform, as in Android, iOS, Windows, and wp8.
+   - **res**—Contains graphics that will be shown natively on the device. The Images folder contains images shown on a web page running in Cordova. The Res folder is where you put icons and splash screens you want to deploy with your application to run locally (by the native device versus through a web view).
+   - **www/scripts**—Contains the JavaScript code you write to enable the features of your application.