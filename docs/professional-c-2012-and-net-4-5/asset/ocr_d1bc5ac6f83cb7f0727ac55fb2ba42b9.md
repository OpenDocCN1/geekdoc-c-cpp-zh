copied to the add-in directory during the build process. These images can be used from the host application as well to display information before the parts are instantiated (code files WPFCalculator/FuelEconomy/FuelCalculatorExtension.cs and TemperatureConversionExtension.cs):

```
[CalculatorExtensionExport(typeof(ICalculatorExtension)),
 Title = "Fuel Economy",
 Description = "Calculate Fuel economy*",
 ImageGri = "Fuel.png")
 public class FuelCalculatorExtension : ICalculatorExtension
 [CalculatorExtensionExport(typeof(ICalculatorExtension)),
 Title = "Temperature",
 Description = "Convert Celsius to Fahrenheit and Fahrenheit to Celsius*",
 ImageGri = "Temperature.png")]
 public class TemperatureCalculatorExtension : ICalculatorExtension
```

# IMPORTING PARTS

Now let's take a look at using the WPF user controls with a WPF hosting application. The design view of the hosting application is shown in Figure 30-4. The application Calculator is a WPF application that loads the functional calculator add-in, which implements the interfaces ICalculator and IOperation, and add-ins with user interfaces that implement the interface ICalculatorExtension. To connect to the exports of the parts, you need imports.

The calculator host application uses the class CalculatorViewModel to bind input and result data to the user interface. The property CalcExtensions contains a list of all available extension add-ins; the property ActivatedExtensions contains a list of the extensions that are loaded (code file WPFCalculator/Calculator/CalculatorViewModel.cs):

![](bbox=[0.51, 0.34, 0.88, 0.54])

FIGURE 30-4

```
using System;
 using System.Collections.ObjectModel;
 namespace Wrox.ProCSharp.MEP
 {
 public class CalculatorViewModel : BindableBase
 {
 private string status;
 public string Status
 {
 get { return status; }
 set { SetProperty(ref status, value); }
 }
 private string input;
 public string Input
 {
 get { return input; }
 set { SetProperty(ref input, value); }
 }
 private string result;
```