
![](img/a2ee65fa12dec630c30eee1873b57f84_347_0.png)

FIGURE 11-11: Visual Studio template directory

![](img/a2ee65fa12dec630c30eee1873b57f84_347_1.png)

FIGURE 11-12: PhoneGapStarter project

Build the application by pressing F5 and the project should run in the emulator as shown in Figure 11-13.

![](img/a2ee65fa12dec630c30eee1873b57f84_348_0.png)

FIGURE 11-13: PhoneGap In Windows 7 emulator

## PhoneGap Tools and IDE

Because PhoneGap apps are created using HTML, CSS, and JavaScript, developers are not restricted to the recommended mobile platform IDEs. Every developer and designer has their own set of tools they like to use when creating HTML, CSS, and JavaScript that will work well in the development cycle of PhoneGap apps.

### TextMate and Notepad++

The most basic tools that you can use to create a PhoneGap app are text editors. TextMate is a text editor for the Mac, and Notepad++ is a text editor for a Windows computer. Because PhoneGap applications use HTML and JavaScript, a text editor is a tool that can be used across platforms. If you are creating an application for iPhone and Android you can create your code in TextMate.

If you are creating your application for BlackBerry, Windows Phone 7, or Android on Windows you can use Notepad++. Using the same editor for multiple platforms gives you consistency while editing. Both TextMate and Notepad++ offer syntax highlighting and code folding.

You can't build and compile using a text editor, but you can perform a great deal of the testing in a web browser or a tool such as Ripple.

### Ripple

Working in an IDE that is not familiar can be very frustrating and a huge waste of time. In many situations it is not acceptable to ask a designer to use Xcode or Eclipse, nor would you want to. Working with tools you are comfortable with is one of the great benefits of working with PhoneGap. Ripple might be one such tool. You can get the Ripple emulator from http://ripple.tinyhippos.com/download. From the download page, you click Install and then click the Add to Chrome button. Once you have Ripple installed, it will place an icon in your Chrome browser's menu bar, which will run the emulator when it is clicked.

Ripple is a mobile emulator that enables developers/designers to run HTML created for PhoneGap apps without having the platform SDKs installed. Figure 11-14 shows a PhoneGap app running in Ripple.

![](img/a2ee65fa12dec630c30eee1873b57f84_349_0.png)

FIGURE 11-14: Ripple mobile environment

### Firebug

Firebug is a plug-in for the Firefox browser. You can get Firebug from https://addons.mozilla.org/en-US/firefox/addon/firebug/. Because it is a Firefox extension, you just have to click on the Add to Firefox button. Firebug is useful for debugging HTML, JavaScript, and CSS. If you are writing a PhoneGap app, and none of your JavaScript is firing, it could be an indication that the JavaScript syntax is incorrect. If you load the .html page in Firefox, you can see the error in the Firefox console as shown in Figure 11-15.

![](img/a2ee65fa12dec630c30eee1873b57f84_350_0.png)

FIGURE 11-15: Firebug console showing syntax error

Another thing that Firebug is good for is inspecting HTML elements. It enables you to see which CSS styles are being applied to that element. The element inspector also enables you to test changes to the HTML and see the effect those changes will have. Firebug also has a layout inspector that shows what the CSS layout looks like and what the margins are, as well as the borders and padding.

### Dreamweaver 5.5

The power of PhoneGap is that someone who knows HTML/CSS can get a mobile app running very quickly. Adobe caught on to this early on, and understood that the people who were using its tools, such as Adobe Fireworks, to create the designs for web applications were often the same people who were implementing the designs with HTML/CSS in Dreamweaver. Adobe knew there would be value in a tool that the Dreamweaver user demographic could use to create mobile applications easily. Dreamweaver is not just a WYSIWYG (what you see is what you get) editor as many believe it to be. Dreamweaver is a powerful tool that contains a great deal of features that enable HTML/CSS implementers to deliver great products.

Just before Adobe acquired Nitobi, it bundled PhoneGap tools to assist with mobile development within Dreamweaver 5.5. Because the target audience was users who may not even know what an SDK is, Adobe made it simple to get the emulators and SDKs for iOS (Mac only) and Android on the machine.

### Setting up the Mobile Environment in Dreamweaver 5.5

You can find the paths to the SDKs in the Mobile Application feature found under the Site Menu settings. If you have a copy of Dreamweaver 5.5, and you have been working through this book chapter by chapter, you should have the SDKs downloaded and working, so just setting the paths to where the SDKs have been installed will do the trick.

If you are working on a machine that does not have the SDKs installed, the Easy Install button next to the Android path does exactly what the name implies: it downloads everything needed to run an Android application in the emulator. If you do not have the iOS SDK installed, there is a link with detailed instructions on how to do so in the Mobile Application setting. Figure 11-16 shows the SDKs configured and ready for use within Dreamweaver 5.5.

![](img/a2ee65fa12dec630c30eee1873b57f84_350_1.png)

FIGURE 11-16: Dreamweaver 5.5 mobile framework configuration

### Creating a PhoneGap Project in Dreamweaver 5.5

After you have set the paths to the mobile frameworks, it's just a matter of creating a new PhoneGap project within Dreamweaver 5.5. Choose Page from Sample > Mobile Starters > jQuery Mobile (PhoneGap) as shown in Figure 11-17 to create a new project.

![](img/a2ee65fa12dec630c30eee1873b57f84_351_0.png)

FIGURE 11-17: New PhoneGap project

After you select the project, Dreamweaver includes the JavaScript Library files for PhoneGap as well as jQuery and jQuery Mobile. At this point you can start adding logic to create the mobile PhoneGap application. When you are ready to see your application run in the emulator, simply select the framework under the Build and Emulate menu group under the Site Menu options as shown in Figure 11-18.

![](img/a2ee65fa12dec630c30eee1873b57f84_351_1.png)

FIGURE 11-18: Running the project

Before your mobile application can be deployed to a device or the market, you need to set some other settings such as the provisioning file for iOS. Specific application framework settings such as the Application Icon, Startup Screen Image, and Target OS are located under the Site Menu > Application option, as shown in Figure 11-19.

Dreamweaver is not the cheapest solution, but if you are used to the environment, or are looking for a rich HTML/CSS IDE, Dreamweaver is a powerful tool for creating PhoneGap applications.

With the understanding of the different development and testing environments that can be used to create PhoneGap mobile apps, you can dive into PhoneGap code.

![](img/a2ee65fa12dec630c30eee1873b57f84_352_0.png)

FIGURE 11-19: Application settings

## PHONEGAP PROJECT

With all of the setup out of the way, you can focus on working with the tools and examining code for mobile apps created with PhoneGap. This section assumes you have a fundamental understanding of HTML, CSS, JavaScript, and jQuery and have worked with these technologies on other platforms.

### Anatomy of a PhoneGap Application

PhoneGap applications have three components:

- Native code: This code isn't modified (with some small exceptions, like the initial setup of an Android application and setting up permissions for Android). Depending on which platform you are working with, your directory structure will match that of the platform. Figure 11-20 shows the directory structure in iOS and Android.

- JavaScript: Residing within the www folder of the PhoneGap project, the PhoneGap JavaScript gives your code access to the native functions of the device.

- HTML/CSS: These files provide the UI layer of the application. The HTML, CSS, and JavaScript files live inside a www folder within the PhoneGap project.

![](img/a2ee65fa12dec630c30eee1873b57f84_352_1.png)

FIGURE 11-20: PhoneGap anatomy
