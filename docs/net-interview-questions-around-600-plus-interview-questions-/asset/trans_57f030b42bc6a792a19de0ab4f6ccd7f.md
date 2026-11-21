

sample we will demonstrate for English and Greek language so I tagged the file with “el” language code.

![](img/2f7f6d57daf7bad0a388e880ce82d059_289_0.png)

Figure 14.12 : Resource file naming conventions

Below are the two resource files defined.

| Name | Value | Name | Value |
| --- | --- | --- | --- |
| [b]PasswordResource1.Text | Καλημέρα ημέρα... | PageResource1.Title | Login Page |
| [b]UserIdResource1.Text | Ονομα χρήστη | [b]UserIdResource1.Text | User ID |
| PageResource1.Title | Login Page(GR) | [b]PasswordResource1.Text | Password |

Figure 14.13 : Greek and English resource files

- Once you have defined your resource files we need to define two attributes “UICulture=Auto” and “Culture=Auto”. See the above figure “Culture Auto in Action”.
- Final step you also need to define resource key at the UI object level. You can see a sample of the same in figure “Culture Auto in Action”.

![](img/2f7f6d57daf7bad0a388e880ce82d059_289_1.png)

Figure 14.14 : Login screen according to settings

Compile the project, run and see the output after changing regional settings for both languages. You should see different outputs as shown in the above figure. Without a single line of code everything works... That's the magic of “UICulture=Auto” attribute.

> Note : You can get the above source code in “Globalization” folder. See for “LoginScreen.aspx” page.

> Note : In the further section we will answer all the below questions in one shot.

## (B) What are satellite assemblies?

## (A) How do we generate Satellite assemblies?

## (A) What is AL.EXE and RESGEN.EXE?

In the previous question you have seen how we can use resource files to store data according to the localized languages. But when you actually go for deployment you will not like to also install the “resx” or “txt” files. It’s definitely not a good deployment practice to install data which can be easily modified. In short how we should install this in a binary format so that no end user can change it. That’s why Microsoft introduced satellite assemblies.

Satellite assemblies are assemblies which do not contain source code. They only contain resource files. You can create a satellite assembly using resgen.exe and al.exe. They are in binary DLL format which makes it easier to ship it during deployment. So finally during deployment you do not need to ship the resx files but only the compiled satellite DLL.

![](img/2f7f6d57daf7bad0a388e880ce82d059_290_0.png)

Figure 14.15 : resgen.exe and al.exe in action

The above diagram will give you a complete picture of how to generate Satellite assembly. You can see from the above figure we need two exe resgen.exe and al.exe. Once you made your resx file or text file you should first convert in to a “.resources” files. This is done by using the resgen.exe. Below is the command snippet for resgen.exe where LoginScreen.aspx.el.resx is the resx file and output is Greek.resources file. If you do not provide the output file name it will generate “LoginScreen.resources”: resgen LoginScreen.aspx.el.resx Greek.resources

You can also generate resx files from txt file using resgen.exe below is the code snippet for the same:-
resgen MyLanguage.txt MyLanguage.resx

The above command snippet will generate a MyLanguage.resx using MyLanguage.txt file. You can make a DLL using resource files and not resx so you should make this conversion.

Now once the resource file is generated it's time to make the compiled assembly of the same so that it can be shipped during deployment. This is accomplished by using the assembly linker tool al.exe provided by Microsoft. Below is the command code snippet for the same.

```
al.exe /out:dll /c:de /embed:greek.resources
```

In the /out switch you need to provide the output DLL name. /c you need to specify the culture of the resource file. /embed you need to specify all the resources which are present in the resource file. As said previously other than strings you can also put image files like GIF, BMP etc. So those physical resources you can specify in the /embed switch. You can specify more than one resource use "," as a separator to specify more than one resource files.

## (I) What's the use of resource manager class?

ResourceManager class helps us to read the resource files and get the values using key.

First you need to create the object of resource manager. You need to specify the resource name and the assembly in the constructor.

```
private ResourceManager objResourceManager = new ResourceManager
("Globalization.resource", Assembly.GetExecutingAssembly());
```

Once the resource manager is populated with details you can then use the GetString function to get by key. For instance in the below code snippet we are using the "cmdAddNew" key to get the value for button "cmdAddNew".

```
cmdAddNew.Text = objResourceManager.GetString("cmdAddNew");
```

## (A) What precautions do we need to take while deploying satellite assemblies?

When we deploy the assembly, the folder structure has to be very organized. Below table shows how the folder structure should be organized. MainFolder is the main application folder. All satellite assemblies should be deployed in the Main application folder within their own respective folder. The respective folder is denoted by the culture code.

| Folder structure | Satellite DLL's in folder | Culture |
| :--- | :--- | :--- |
| MainFolder | Language.dll | Invariant Culture |
| MainFolder/hi | Language.resources.dll | Hindi |
| MainFolder/el | Language.resources.dll | Greek |
| MainFolder/en-ca | Language.resources.dll | English Canada |
| MainFolder/ne | Language.resources.dll | Nepali |

You can see from the above figure Hindi satellite assembly is deployed in hi folder, Greek satellite assembly is deployed in el folder and so on. If the program does not find resource file for a culture it uses the invariant culture satellite assembly. The above folder structure is a strict requirement when we deploy the satellite assembly. Any mismatch in the folder structure will lead to inappropriate results.

## (A) Can we get a strongly typed resource class rather than using resource manager?

In the previous question we had seen how ResourceManager class can be used to read the string from the resource file. But there has been considerable improvement in VS.Net 2005 for resource support. You no more need to load using ResourceManager class. Though Microsoft has still kept it for backward compatibility. You can now get strongly typed classes in your VS.Net IntelliSense as shown in the figure below.

![](img/2f7f6d57daf7bad0a388e880ce82d059_292_0.png)

Figure 14.17 : Strongly typed resource class

All belong to Resources namespace. Let's do a small sample and see how the strongly typed classes work in VS.NET 2005 and the simplicity which they bring while implementing globalization in projects. Below is the screen shot of the project. It's basically a simple login screen with user id and password text boxes. User has options to select the language. Currently only two languages are provided English and Greek. Depending on the languages selected the user id and password label values will be displayed.

![](img/2f7f6d57daf7bad0a388e880ce82d059_292_1.png)

Figure 14.18 : Strongly typed project

Note : In the globalization project you can get the project sample in “LoginScreenUsing StrongType.aspx”.

Below is the code snippet which describes the various important sections of the code. First thing are the resource files. We have generated two resource files one for Greek with el and second is the general resource file which will be used when the regional code does not match.

```
private void setCulture()
{
    string strCulture = ddlLanguages.SelectedItem.Value;
    Thread.CurrentThread.CurrentCulture = new CultureInfo(strCulture);
    Resources.Resource.Culture = Thread.CurrentThread.CurrentCulture;
    UpdateUI();
}
private void UpdateUI()
{
    lblUserId.Text = Resources.Resource.lblUserIdResource1.ToString();
    lblPassword.Text = Resources.Resource.lblPasswordResource1.ToString();
}
```

Directly refer using the resources namespace.

Take the culture code from the drop down and set the current thread accordingly

![](img/2f7f6d57daf7bad0a388e880ce82d059_293_0.png)

Greek resource file

General resource file. Currently it's english

Figure 14.19 : Walkthrough for using the resources namespace

- First is set the culture information for the current thread with the new culture info object. StrCulture has the language code which is currently selected in the drop down.
- Thread.CurrentThread.CurrentCulture = new CultureInfo(strCulture);
- We set the same culture to the Resource class.

