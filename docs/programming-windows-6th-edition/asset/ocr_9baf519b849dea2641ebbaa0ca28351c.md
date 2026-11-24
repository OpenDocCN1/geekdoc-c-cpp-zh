# Slider and the Formatted String Converter

In both ColorScroll programs so far, the TextBlock labels at the bottom show the current values of the Slider in hexadecimal. It's not necessary to provide these values from the code-behind file. It could be done with a data binding from the Slider to the TextBlock. The only thing that's required is a binding converter that can convert a double into a two-digit hexadecimal string.

It's disturbing to discover that the FormattedStringConverter class I described in Chapter 4, “Presentation with Panels,” in connection with the WhatSizeWithBindingConverter project will not work in this case. You're welcome to try it out, but you'll discover (if you don't already know) that a hexadecimal formatting specification of “X2” can be used only with integral types and the Value property of the Slider is a double.

However, in this case it might make more sense to write a very short ad hoc binding converter, particularly when you realize it can be used for two purposes, as I'll discuss next.

# Tooltips and Conversions

As you manipulate the Slider controls in either ColorScroll program, you've probably noticed something peculiar: the Slider has a built-in tooltip that shows the current value in a little box. That's a nice feature except that this tooltip shows the value in decimal but the program insists on displaying the current value in hexadecimal.

If you think it's great that the Slider value is displayed in both decimal and hexadecimal, skip to the next section. If you'd prefer that the two values be consistent—and that they both display the value in hexadecimal—you'll be pleased to know that the Slider defines a ThumbToolTipValueConverter property that lets you supply a class that performs the formatting you want. This class must implement the IValueConverter interface, which is the same interface you implement to write binding converters.

However, a converter class for the ThumbToolTipValueConverter property can't be as sophisticated as a converter class for a data binding because you don't have the option of supplying a parameter for the conversion. On the plus side, the converter class can be very simple and do only what is required for the particular case.

The ColorScrollWithValueConverter project defines a converter dedicated to converting a double to a two-color string indicating the value in hexadecimal. The name of this class is almost longer than the actual code:

```
Project: ColorScrollWithValueConverter | File: DoubleToStringHexByteConverter.cs
using System;
using Windows.UI.Xaml.Data;
namespace ColorScrollWithValueConverter
{
```