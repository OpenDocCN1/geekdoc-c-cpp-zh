Even though a CDN link is very easy to set up, you are relying on a script that is hosted externally. This is why you have the option of building the library from the source and then just copying it directly into your project folder. Here are the steps you can follow to build the library by using Node.js Package Manager (NPM):

+   1. Install Node.js on your machine.

+   2. Execute npm init -y command in any folder.

+   3. Execute the following command to install the latest version of the SignalR library:

```
npm install @microsoft/signalr
```

+   4. Now you should have a node_modules folder inside the folder where you have initiated the NPM project from. Inside this folder, you can navigate to the following path:

```
@microsoft/signalr/dist/browser
```

This folder will contain signalr.js and signalr.min.js files. You can copy either of these files into an appropriate place inside the wwwroot folder of your ASP.NET Core project. These files are equivalent. The only difference between them is that signalr.js contains all the scripts in human-readable form, whereas signalr.min.js is minified, which means that all unnecessary characters (such as whitespaces) have been removed and all variable names have been shortened. This script is no longer human-readable but will occupy significantly less space.

Then, you just need to insert a reference to this file into the _Layout.cshtml file in the same place that you would insert the script element with the CDN link (assuming you have placed the signalr.js file into the signalr folder inside the lib folder):

```
<script src="~/lib/signalr/signalr.js"></script>
```

Our library is now ready: Now, we will need to build our client by adding appropriate HTML markup and JavaScript.

# Adding HTML markup for SignalR client

To add the markup for our SignalR client, we will open the Index.cshtml file inside the Pages folder and replace the HTML markup inside the file with the following:

```
<div class="row" style="padding-top: 50px;">
```

```
<div class="col-md-4">
```

```
</div>
```

```
<div class="col-md-7">
```

```
<p>SignalR Messages:</p>
```