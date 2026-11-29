Remember that the default behavior is for Sys.BindingMode.auto to use two-way binding if the target is an input, select, or textarea element, or a component that implements the Sys.INotifyPropertyChanged interface; otherwise it is one-way. Because you most likely create input controls to query input from the user, and you need two-way binding for that, in most cases, you will not change the default, which means that you can omit the mode parameter.

Using two-way data binding, you can load the value of a textbox into a global variable (username) and then display the global variable with a span:

```
```html
<input type="text"
   sys:value="{ binding username, source:{ window } }" />
<br />
Hello
<span sys:innertext="{ binding username, source:{ window } }"></span>
```
Code file [3-AjaxLibrary/13-TwoWayBinding.htm] available for download at Wrox.com
```

Two-way data binding also opens the door for many useful data-binding scenarios. For example, you can bind a UI element's property to another UI element's property. In the following example, you can see a textbox and a checkbox, and the checked property of the checkbox is bound directly to the disabled property of the textbox, so the user must clear the checkbox to enable editing:

```
```html
<input type="text"
   id="txt"
   sys:value="{ binding username, source:{ window } }"
   sys:disabled="{ binding checked, source:{ chk } }" />
<input type="checkbox" id="chk" />
<label for="chk">Disable editing</label>
```
Code file [3-AjaxLibrary/13-TwoWayBinding.htm] available for download at Wrox.com
```

The entered name is displayed on the page when the user navigates away from the textbox (the input control loses focus), as shown in Figure 19-10.

![](bbox=[0.58, 0.63, 0.92, 0.7])

# Custom Converters

If you are familiar with Windows Presentation Foundation (WPF), you have probably realized the similarities between the WPF data-binding syntax and the live binding in the Ajax Library. Another common point is the concept of converters.

If you have a data source and you want to bind its value to a UI element's property, it can happen that they have different types. If it happens anywhere else in code and not in a declarative expression, you would probably cast your data value to the property's type, or call a helper function to resolve the data type mismatch. The concept of converters helps you to implement this functionality in a standardized way with a maximum level of code reuse.

In addition to the source and the mode parameters, the live binding syntax lets you specify a convert and a convert back function. The convert function is called when the data flows from