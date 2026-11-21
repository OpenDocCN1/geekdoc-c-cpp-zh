You can also generate resx files from txt file using resgen.exe below is the code snippet for the same:-
resgen MyLanguage.txt MyLanguage.resx

The above command snippet will generate a MyLanguage.resx using MyLanguage.txt file. You can make a DLL using resource files and not resx so you should make this conversion.

Now once the resource file is generated its time make the compiled assembly of the same so that it can be shipped during deployment. This is accomplished by using the assembly linker tool al.exe provided by Microsoft. Below is the command code snippet for the same.

```
al.exe /out:dll /c:de /embed:greek.resources
```

In the /out switch you need to provide the output DLL name. /c you need to specify the culture of the resource file. /embed you need to specify all the resources which are present in the resource file. As said previously other than strings you can also put image files like GIF, BMP etc. So those physical resources you can specify in the /embed switch. You can specify more than one resource use "," as a separator to specify more than one resource files.

# (I) What's the use of resource manager class?

ResourceManager class helps us to read the resource files and get the values using key.

First you need to create the object of resource manager. You need to specify the resource name and the assembly in the constructor.

```
private ResourceManager objResourceManager = new ResourceManager
("Globalization.resource","System.Reflection.Assembly.GetExecutingAssembly());
```

Once the resource manager is populated with details you can then use the GetString function to get by key. For instance in the below code snippet we are using the "cmdAddNew" key to get the value for button "cmdAddNew".

```
cmdAddNew.Text = objResourceManager.GetString("cmdAddNew");
```

# (A) What precautions do we need to take while deploying satellite assemblies?

When we deploy the assembly, the folder structure has to very organized. Below table shows how the folder structure should be organized. MainFolder is the main application folder. All satellite assemblies should be deployed in the Main application folder with in there own respective folder. The respective folder is denoted by the culture code.

| Folder structure | Satellite DLL's in folder | Culture |
| :--- | :--- | :--- |
| MainFolder | Language.dll | Invariant Culture |
| MainFolder/hi | Language.resources.dll | Hindi |
| MainFolder/el | Language.resources.dll | Greek |
| MainFolder/en-ca | Language.resources.dll | English Canada |
| MainFolder/ne | Language.resources.dll | Nepali |