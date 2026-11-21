
## How to test an ASP.NET web site

When you test a web site or application, you try to make it fail. In other words, the goal of testing is to find all of the errors. When you debug an application, you find the cause of all of the errors that you've found and fix them.

To test an ASP.NET application, you typically start by running from Visual Studio in the default browser. Then, you test the application with other web browsers to make sure it works right in all of them, even if they're all using the same application at the same time.

### How to test a web site

Unless you've changed it, Windows uses Internet Explorer as its default browser. Figure 5-1 presents six different ways you can run a web application with the default browser. Three of these techniques start the debugger so you can use its features to debug any problems that might arise. The other three don't start the debugger.

The first time you run a web application using one of the first three techniques, Visual Studio displays a dialog box indicating that debugging isn't enabled in the web.config file. From this dialog box, you can choose to enable debugging, or you can choose to run the application without debugging. In most cases, you'll enable debugging so you can use the debugger with your application.

All of the techniques in this figure except the View in Browser command start the application and display the application's designated start page. However, the View in Browser command displays the selected page. For example, if you right-click the Cart page and choose View in Browser, the Cart page will be displayed. This command is useful if you want to test a page without having to navigate to it from the designated start page.

Once you've thoroughly tested an application with your default browser, you'll want to test it for browser incompatibilities. To do that, you need to run your application in all of the common browsers to make sure it looks and works the same in all of them. To do that, you can use the techniques in this figure. You can either change the default browser that Visual Studio uses, or you can use the Browse With dialog box to temporarily change the browser.

## The Browse With dialog box

![](img/5851b0288f4f8850a77a096ee3768af3_188_0.png)

### How to run an application in the default browser with debugging

- Click the browser name in the Standard toolbar, press F5, or choose the DEBUG→Start Debugging command.

### How to run an application without debugging

- Press Ctrl+F5, choose DEBUG→Start Without Debugging, or right-click a page in the Solution Explorer and choose View in Browser.

### How to stop an application that's run with debugging

- Press Shift+F5, click the Stop Debugging button in the Debug toolbar, or choose DEBUG→Stop Debugging.

### How to run an application in a different browser

- If you want to change the default browser, click on the down arrow to the right of the browser name in the Standard toolbar, as shown above. Then, run the application.
- If you want to run an application in a different browser without changing the default, click Browse With in the drop-down list or Browse With in the shortcut menu for a form. Then, in the Browse With dialog box, select the browser you want to use and click the Browse button to run the application without debugging.

### Description

- If you run an application with debugging, you can use Visual Studio's built-in debugger to find and correct program errors.

## How to test a web site in two or more browsers at the same time

As you learned in chapter 3, you always need to test your web sites in all of the common browsers to prevent browser incompatibilities. For database applications, though, you also need to test your applications in two or more browsers at the same time. That way, you can find and correct concurrency errors. Those errors can occur when two different users try to make changes to the same row in a database table at the same time.

Figure 5-2 shows how to run your web site in more than one browser on your own computer when you're using IIS Express. This is possible because IIS Express, which hosts your web site, automatically starts when you open Visual Studio. This means that as long as Visual Studio is running, you can run your site in more than one browser. You just need to know the URL of your site.

The easiest way to get the URL is to run your web site from within Visual Studio using one of the methods in the previous figure. Then, copy the URL from the browser's address bar and paste it into one or more additional browsers. This is illustrated by the Internet Explorer and Firefox browsers in this figure. In this example, Internet Explorer was opened by Visual Studio so the Visual Studio debugger can be used to debug any errors that occur. Then, the Firefox browser was opened separately and the URL was copied from Internet Explorer into the Firefox address bar.

## The Cart application running in two browsers at the same time

![](img/5851b0288f4f8850a77a096ee3768af3_190_0.png)

### How to test a web site in two or more browsers with IIS Express

- IIS Express automatically starts when you start Visual Studio 2012. Then, you can open your web site in multiple browsers by opening new browsers and copying the URL from your default browser into the address bars of the other browsers.

### Description

- When you run an application in two or more browser windows simultaneously, you can test whether the application handles concurrency errors properly.
- If you open one of the browsers that's testing an application from within Visual Studio, you can use the debugger to help you debug.

## How to use the Exception Assistant

As you test an ASP.NET application, you may encounter runtime errors that prevent an application from executing. When that happens, an exception is thrown. Often, you can write code that anticipates these exceptions, catches them, and processes them appropriately. If an exception isn't caught, however, the application enters break mode and the Exception Assistant displays a dialog box like the one in figure 5-3.

As you can see, the Exception Assistant dialog box indicates the type of exception that occurred and points to the statement that caused the error. In many cases, this information is enough to determine what caused the error and what should be done to correct it. For example, the Exception Assistant dialog box in this figure indicates that the input string isn't in a correct format, and that the problem was encountered in this line of code for the Order page:

```
cart.AddItem(selectedProduct,
Convert.ToInt32(txtQuantity.Text));
```

Based on that information, you can assume that the Text property of the txtQuantity control contains a value that can't be converted to an integer, since the AddItem method of the cart object accepts an integer as its second parameter. This could happen if the application didn't check that the user entered an integer value into this control. (To allow this error to occur, I disabled the range validator for the Quantity text box on the Order page.)

Many of the exceptions you'll encounter will be system exceptions like the one shown here. These exceptions apply to general system operations such as arithmetic operations and the execution of methods. If your applications use ADO.NET, you can also encounter ADO.NET and data provider exceptions. If, for example, the connection string for a database is invalid, a data provider exception will occur. And if you try to add a row to a data table with a key that already exists, an ADO.NET error will occur. More about this in section 3.

In some cases, you won't be able to determine the cause of an error just by analyzing the information in the Exception Assistant dialog box. Then, to get more information about the possible cause of an exception, you can use the list of troubleshooting tips in the dialog box. The items in this list are links that display additional information in a Help window. You can also use the other links in this dialog box to search for more help online, to display the content of the exception object, and to copy the details of the exception to the clipboard. If you still can't determine the cause of an error, you can use the Visual Studio debugger to help you locate the problem.
