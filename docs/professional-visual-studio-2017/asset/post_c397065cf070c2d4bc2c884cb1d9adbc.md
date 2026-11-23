
<Attribute name="lang" value="c#"/>
</ContentAttributes>
</VSContent>

After you have saved the snippet, add both the .vscontent file and the SayHello.snippet file to a .zip file. Then change the extension on that file to .vsi instead of .zip. The file is ready for you to give to your friends and colleagues; when they double-click it, the snippet will be installed into Visual Studio.

## ACCESSING REFACTORING SUPPORT

There are a number of ways to invoke the refactoring tools in Visual Studio 2017, including from the right-click context menu, light bulbs, and the Edit > Refactor menu option. Regardless of your entry point, the refactoring user experience includes contextual awareness to help smooth the process. Specifically, the context menu shows only the items that apply to the currently selected code and the cursor position. In addition, you can use light bulb as the starting point for any refactoring, and it is only present when there are refactorings that apply to the current context. The full list of refactoring actions available within Visual Studio 2017 includes Rename, Extract Method, Encapsulate Field, Extract Interface, Promote Local Variable to Parameter, Remove Parameters, and Reorder Parameters. You can also use Generate Method Stub and Remove and Sort Usings, which can be loosely classified as refactoring. And two new refactoring actions have been added: Inline Temporary Variable and Inline Local. The good news for VB developers is that Visual Studio 2017 provides support for all these refactorings. It’s just one more thing you can attribute to the development of the Roslyn compiler.

## REFACTORING ACTIONS

The following sections describe each of the refactoring options and provide examples of how to use built-in support for both C# and VB (when appropriate).

## Extract Method

One of the best ways to start refactoring a long method is to break it up into several smaller methods. The Extract Method refactoring action is invoked by selecting the region of code you want moved out of the original method and selecting Extract Method from the quick action options or using the Refactor > Extract Method context menu option.

The mechanism for naming your new method utilizes the same interface that code snippets do. When you select Extract Method, the method is immediately removed from its current location and padded to a new method. The name of the method is set to NewMethod, and a call to the new method replaces the extracted code block in the original call site. The method name is highlighted, and if you change it (as you are likely to), the name of the method at the calling site is changed as well. If there are variables within the block of code to be extracted that were used earlier in the original method, they automatically appear as variables in the method signature.

For example, in the following code snippet, if you want to extract the conditional logic into a separate method, you can select the code, shown in bold, and choose Refactor > Extract Method from the right-click context menu:

```
C#
private void button1_Click(object sender, EventArgs e)
{
    string connectionString =
    Properties.Settings.Default.ConnectionString;
    if (connectionString == null)
    {
        connectionString = "DefaultConnectionString";
    }
    MessageBox.Show(connectionString);
    /* ... Much longer method ... */
}
```

The result of the refactor is illustrated in Figure 8-9.

![](img/4b094f2fedf2a850ca45ab75a3c83389_304_0.png)

### FIGURE 8-9

At this point, the Extract Method refactor is finished, and you are now in a Rename refactor. In this case, the Rename is related to the name of the method you just extracted. Your cursor is placed in the name of the new method. As you change the name, the change is immediately reflected in both locations. Notice the area in the top right of Figure 8-9. This area controls the Rename refactor. It contains a couple of options that are described in the “Rename” section later in this chapter. But more importantly, it includes an Apply button that must be clicked to confirm the renaming of the method from NewMethod to whatever you entered.

## Encapsulate Field

Another common task when refactoring is to encapsulate an existing class variable with a property. This is what the Encapsulate Field refactoring action does. To invoke this action, select the variable you want to encapsulate, and then choose Quick Actions and Refactorings from the context menu. This displays the list of refactoring options, as shown in Figure 8-10.

![](img/4b094f2fedf2a850ca45ab75a3c83389_305_0.png)

### FIGURE 8-10

Choose the type of encapsulation you want to use. The difference, as indicated by the and use property, and but still use field text, is whether existing references to the public field will continue to use the private field or use the public property instead. The name of the created property is generated from the name of the selected variable.

## Extract Interface

As a project goes from prototype or early-stage development to a full implementation or growth phase, it’s often necessary to extract the core methods for a class into an interface to enable other implementations or to define a boundary between disjointed systems. In the past you could do this by copying the entire method to a new file and removing the method contents, so you were just left with the interface stub. The Extract Interface refactoring action enables you to extract an interface based on any number of methods within a class. When this refactoring action is invoked on a class, the user interface in Figure 8-11 displays.

![](img/4b094f2fedf2a850ca45ab75a3c83389_305_1.png)

### FIGURE 8-11

Choose the Extract Interface option and the dialog shown in Figure 8-12 appears. This enables you to select which methods are included in the interface. When selected, those methods are added to the new interface. The new interface is also added to the original class.

![](img/4b094f2fedf2a850ca45ab75a3c83389_306_0.png)

### FIGURE 8-12

## Change Signature

Sometimes it's necessary to completely reorder parameters or remove parameters from the method signature. This is often for cosmetic reasons, but it can also aid readability and is sometimes warranted when implementing interfaces. Or perhaps the parameter is no longer needed by the underlying functionality.

When you're modifying a method signature, one of the challenges is finding the method calls that are affected. By using the refactoring function, you can considerably reduce the searching that must be done for any compilation errors that would occur. This function is also particularly useful when there are multiple overloads for a method, and changing the signature may not generate compile errors; in such a case, runtime errors may occur due to semantic, rather than syntactical, mistakes.

To access the Change Signature functionality, select the method to be modified and choose Quick Actions and Refactorings from the context menu. That displays the interface shown in Figure 8-13.

![](img/4b094f2fedf2a850ca45ab75a3c83389_307_0.png)

### FIGURE 8-13

Selecting the Change Signature option causes the Change Signature dialog, as shown in Figure 8-14, to appear. Through this dialog, you can move parameters up and down in the list according to the order in which you want them to appear, or you can remove them completely. When you're finished, click OK to complete the refactoring.

![](img/4b094f2fedf2a850ca45ab75a3c83389_307_1.png)

### FIGURE 8-14

## Inline and Explaining Variables

These two refactorings provide both sides of a common scenario. That scenario revolves around the user of temporary, local variables in a method.

The purpose of the Inline Temporary Variables refactor is best demonstrated with code. Consider the following method.

C#

```
public void MethodXYZ(string name)
{
    var data = InternalMethod(2.0);
    var result = AnotherInternalMethod(name, data);
}
```

The inlining of the temporary variable data results in the parameter line for AnotherInternalMethod containing the call to InternalMethod instead of using the data variable. The refactor is accessed through the Quick Actions and Refactorings option in the right-click context menu after selecting the variable. The interface is visible in Figure 8-15. The preview section of Figure 8-15 should give you a decent indication of what the inlining would look like.

![](img/4b094f2fedf2a850ca45ab75a3c83389_308_0.png)

### FIGURE 8-15

The Introduce explaining variable refactor goes the other way. In this case, you select the expression that is used in the method signature. The Quick Actions and Refactorings option in the context menu displays the interface (seen in Figure 8-16) that allows you to create an explaining variable that is placed back into the method signature.
