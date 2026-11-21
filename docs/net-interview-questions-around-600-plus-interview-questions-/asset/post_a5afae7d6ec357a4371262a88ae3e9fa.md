
Length of the string is also of prime importance. It's a noted fact that when we translate English language into other language the words increase by minimum 30 to 40 %. For instance you can see from the below figure how the Hindi text has increased as compared to English text.

![](img/2f7f6d57daf7bad0a388e880ce82d059_282_0.png)

### Figure 14.2 : Text length increase

So all your labels, message boxes have to be designed in such a way that this text size mismatch is adjusted. Do not crowd all your fields on one screen you will definitely end with the text length issue. Leave some room for expansion.

Decimal separator varies from locale to locale. For instance 25.12 in the United States is 25,12 in Greece or Germany. Yes you guessed right the decimal separator in Europe is a "," (Comma).

![](img/2f7f6d57daf7bad0a388e880ce82d059_282_1.png)

### Figure 14.3 : Different sorting order according to locale

Calendar changes from country to country. Definitely Gregorian calendar is the most used. But there are some other calendars like Hebrew, Islamic, Chinese etc. All these calendars have huge differences. For instance Nepal follows Nepali Calendar which is 56.7 years ahead of Gregorian calendar. So according to cultural settings user can expect the dates accordingly.

Sort order is affected by language. You can see from the figure below Hindi and English languages have different sorting order.

Time varies from locale to locale. For instance an 8 PM in India is 20:00 in Europe. In Europe there is no concept of AM and PM.

If you are using built-in fonts use the resource file to bundle the same. You can load the fonts from the resource file rather than telling the user explicitly to install the fonts in his PC.

Keyboards layout changes according locale and region. So be careful while designing the shortcut keys. The function keys are mostly present in all keyboards. Probably you can consider the function keys for shortcut keys. Below is a sample Hindi keyboard. If you define CTRL + V as a shortcut for paste functionality it can create confusion for Hindi users on the below keyboard.

![](img/2f7f6d57daf7bad0a388e880ce82d059_283_0.png)

### Figure 14.4 : Localized Hindi keyboard

Courtesy : Image taken from http://www-306.ibm.com/

So you can see from the above points that making software adapt to global culture is not only related to string translation. It's much beyond that.

### (I) How do we get the current culture of the environment in windows and ASP.NET?

"CultureInfo.CurrentCulture" displays the current culture of the environment. For instance if you are running Hindi it will display "hi-IN". Please note one thing in mind "CurrentCulture" will only give you the culture on which your application is running. So if it's a windows application this will work fine. But in ASP.NET 2.0 we need to know what culture the end user has.

For a real international website different users can log in with different culture. For instance you can see from the given figure below different users are logging in with different regional settings. Client browser sends the information in the request headers to the server. For instance a Korean user will send "KO" in the request headers to server. We can get the value using the "Request.UserLanguages".

![](img/2f7f6d57daf7bad0a388e880ce82d059_284_0.png)

### Figure 14.5 : Different users logging in from different countries

Regional settings are defined on the user's browser as shown below. Click on Tools – Internet options – Languages. You can then add languages in the language preference box. Using “Move up” and “Move down” you can define the priority of the languages. In the below figure we have four languages defined with “Hindi” language set at the top priority. “Request.UserLanguages” returns back an array of string with the sorted order defined in your language preference tab of the browser.

![](img/2f7f6d57daf7bad0a388e880ce82d059_284_1.png)

### Figure 14.6 : Setting language preferences in browser

Below is the code snippet which shows how we can display the user languages. The first figure is the code snippet which shows how to use “Request.UserLanguages”. The second figure shows the output for the same.

```
protected void Page_Load(object sender, EventArgs e)
{
foreach(string strlang in Request.UserLanguages)
{
Response.Write(strlang + "<br>");
}
}
```

This will return an array of languages supported by the end user's browser.

### Figure 14.7 : Request.UserLanguages in action

![](img/2f7f6d57daf7bad0a388e880ce82d059_285_0.png)

### Figure 14.8 : Output from Request.UserLanguages

One of the things to be noted is “q” value. “q” stands for quality factor. In the above figure the quality factor means the following :

> "I prefer Hindi, but will accept English US (with 80% comprehension) or Greek (with 50% comprehension) or French (with 30 % comprehension)."

Just for Non-English speakers meaning of Comprehension.

It is the process of understanding and constructing meaning from a piece of text.

The comprehension is from the perspective of the end user. It says the end browser user will understand with this much comprehension for that language. For instance in the above example the end browser understands English comprehension of 80 %.

Note : You can find the sample to display the user languages in “Globalization” folder. Run “DisplayAllLanguageSettings.aspx” and see the output. Just to mention the source is coded in VS.NET 2005 so if you try to open it using VS.NET 2003 you can get errors.

### (B) Which are the important namespaces during localization and globalization?

There are two most important namespaces :

- System.Globalization - contains classes that define culture-related information, including the language, the country/region, the calendars in use, the format patterns for dates, currency and numbers, and the sort order for strings.
- System.Resources - provides classes and interfaces that allow developers to create, store, and manage various culture-specific resources used in an application. With this namespace you can read a resource file and display it according to the user's culture.

### (B) What are resource files and how do we generate resource files?

Resource files are files which contain program resources. Many programmers think resource files for only storing strings. But you can also store bitmaps, icons, fonts, wav files into resource files.

In order to generate resource file you need click on tools – generate local resource as shown in the figure below. Do not forget to keep page in designer view else you will not see the option. Once you generate the resource file you will see the resx file generated in the solution explorer.

![](img/2f7f6d57daf7bad0a388e880ce82d059_286_0.png)

### Figure 14.9 : Generating resource files using IDE

If you see the resource file it has basically key and the value for the key.

If you see the above figure the key is basically the object name. You can see the Label1 has some value stored in the resource file.

![](img/2f7f6d57daf7bad0a388e880ce82d059_287_0.png)

### Figure 14.10 : Resource file in action

### (I) Can resource file be in any other format other than resx extensions?

Yes they can be in .txt format in name and value pairs. For instance below is a simple .txt file with values.

```
lblUserId = User Id
lblPassword = Password
cmdSubmitPassword = Submit
```

### (I) How is resource files actually used in project?

### (A) How can we use Culture Auto in project?

> Note : Hmmm we have talked so much theoretically it's time to see something practically in action. Let's make small project to understand how we can implement the same. In Globalization folder you can run the “LoginScreen.aspx” to see it practically. Below goes the explanation.

We will make a simple login screen which we will try to use for English as well as Greek.

> Note : I was thinking of using Hindi as the second language. But while writing this tutorial my Hindi culture settings was not properly installed so switched to Greek. Well I worked in Greece for 2 years it was a lovely country. This answer I dedicate to the wonderful days spent in Greece.

The login screen will display English settings when an English user logs in and Greek Settings when a Greek user logs in. So below are the steps to start with.

![](img/2f7f6d57daf7bad0a388e880ce82d059_288_0.png)

### Figure 14.11 : Culture Auto in action

In the above figure you can see the login page. You can find the same in CD as named “LoginScreen.aspx”. It’s a simple page with two labels and two text boxes. Now the labels values i.e. “User ID” and “Password” should be changed according to regional settings set on the browser. So below are the steps for the same :

- Make two resource files as shown below one for Greek and other for English. There are three types defined for “User ID”, “Password” and the main title of the page. One important thing to note is the naming convention of the files. You need to tag the naming convention with the language code. You can see from the below figure the resource files naming convention is divided into three parts File name, Language code and resource file extension. In this
