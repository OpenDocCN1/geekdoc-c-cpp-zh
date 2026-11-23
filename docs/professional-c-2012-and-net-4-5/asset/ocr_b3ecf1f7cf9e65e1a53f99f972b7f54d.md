Using the Object Browser it's easy to look at the classes from the Windows Runtime by selecting Windows as the browsing scope, and the subset of .NET classes available by selecting .NET for Windows 8 apps as the browsing scope. Windows uses the Windows.winmd file from the directory <Program Files (x86)> \ Windows Kits\8.0\References\CommonConfiguration\Neutral, and the .NET subset can be found at <Program Files (x86)>\Reference Assemblies\Microsoft\Framework\.NETCore\v4.5. These files contain only metadata information that defines what is available.

# Language Projections

The metadata information is used to create different projections that vary according to the programming language. The Windows Runtime looks different when using it from C++, C#, and JavaScript. This section creates two sample Windows 8 apps to demonstrate the differences between JavaScript and C#. The applications contain a button and an image. Clicking the button starts a file picker that enables the user to select an image, which is then displayed.

The first application built uses JavaScript. To begin, select the JavaScript Windows Store Blank App template. The generated HTML file, default.html, is modified to contain button and img elements as shown in the following code snippet (code file ProjectionWithJavaScript/default.html):

```
<button id="selectImageButton"Select an Image</button>
<p />
<img alt="Some Image" src="images/logo.png" id="image1" />
```

The JavaScript file, default.js, is also created from the Visual Studio template. This file contains an event handler that is added to the onclickactivated event of the app. As the name suggests, this event handler is invoked when the application is activated. You just add functionality after the call to setPromise. Promise objects (one is returned from setPromise and the then and done functions are the JavaScript variants of asynchronous programming. With C#, the async and await keywords are used instead. The WinJS.UI.processAll function processes all elements of the page and manages binding. This example focuses on the code that happens after—that the done function invokes the function that is passed as a parameter as soon as processing is completed. With the implementation of this function, a click event handler is added to the selectImageButton. The function that is passed to the addEventListener function is invoked as soon as the button is clicked.

Now we are getting into the Windows Runtime code. A fileOpenPicker from the namespace Windows.Storage.Pickers is invoked. This picker requests a file from the user. To specify a preferred directory, the suggestedStartLocation is set to windows. Storage. Pickers.PickerLocationId.picturesLibrary. Then file extensions added to the file type filter list. fileTypeFilter is a property of the FileOpenPicker. This property requires a IVector<String> collection and with JavaScript, to add items to the collection the append function is invoked. Calling file pickSingleFileAsync the user is asked for a file to open. As soon as the result is retrieved, the then function defines what should be done next. The file argument is used to create a BLOB object that is assigned to the src attribute of the image element, enabling the selected image file to be shown in the UI. The following code shows how to accomplish all this (code file ProjectionWithJavaScript/js/default.js):

```
(function () {
    'use strict';
    var app = WinJS.Application;
    var activation = Windows.ApplicationModel.Activation;
    WinJS.strictProcessing();
    app.onactivated = function (args) {
        if (args.detail.kind === activation.ActivationKind.launch) {
            if (args.detail.previousExecutionState !== activation.ApplicationExecutionState.terminated) {
```