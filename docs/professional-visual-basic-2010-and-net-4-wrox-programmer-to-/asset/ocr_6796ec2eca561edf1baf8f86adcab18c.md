With this construction in place, you can now grab the appropriate value of the LabelText global resource, depending on the language preference of the end user requesting the page. To make this work, you use the keyword Resources followed by a colon. Next, you specify the name of the resource file. In this case, the name of the resource file is Resource, because this statement goes to the Resource.resx and Resource.es.resx files in order to find what it needs. After specifying the particular resource file to use, the next item in the statement is the key — in this case, LabelText.

Another way to achieve the same result is to use some built-in dialogs within Visual Studio. Highlight the server control you want in Visual Studio from Design view so that the control appears within the Properties window. For my example, I highlighted a Label server control. From the Properties window, click the Properties button within the Expressions property. This launches the Expressions dialog, where you can bind the LabelText value to the Text property of the control, as shown in Figure 27-15.

![](bbox=[0.09, 0.28, 0.75, 0.6])

# FIGURE 27-15

To make this work, highlight the Text property in the Bindable properties list. Then select an expression type from the drop-down list on the right-hand side of the dialog. Your options include AppSettings, ConnectionStrings, and Resources. Select Resources. You are then asked for the ClassKey and ResourceKey property values. The ClassKey is the name of the file that should be utilized. In this example, the name of the file is Resource.resx, so use the Resources keyword as a value. You are provided with a drop-down list in the ResourceKey property section, with all the keys available in this file. Because only a single key exists at this point, only the LabelText key appears in this list. Make this selection and click OK. The Label server control changes and now appears as it was presented earlier in the two-line code block.

Note that the resources provided via global resources are available in a strongly typed manner. For instance, you can programmatically get at a global resource value by using the construction presented in the following example:

```
Label3.Text = Resources.Resource.LabelText.ToString();
```

Figure 27-16 shows that you have full IntelliSense for these resource values.

However in the case that the sample download changes shown for the .aspx file were maintained (although commented out). Enabling this line in the sample application, combined with a request that specifies a Spanish language culture, results in a page with the Spanish text for Label3.