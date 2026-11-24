The current cursor position is given by the property value; we set it to the middle of the range:

```
slider$value
```

```
[1] 0
```

```
slider$value <- 50
```

A slider has several aesthetic properties. We set our slider to be oriented horizontally (vertical is the default) and place the tick marks below the slider, with a mark every ten values:

```
slider$orientation <- Qt$Qt$Horizontal
slider$tickPosition <- Qt$Qt$Slider$TicksBelow
slider$tickInterval <- 10
```

The valueChanged signal is emitted whenever the value property is modified. An example is given below, after the introduction of the spin box.

# Spin boxes

There are several spin-box classes: QSpinBox (for integers), QDoubleSpinBox and QDateTimeEdit. All of these derive from a common base, QAbstractSpinBox. As our slider is integer-valued, we will introduce QSpinBox here. Configuring a QSpinBox proceeds much as it does for QSlider:

```
spinbox <- Qt$QSpinBox()
spinbox$minimum <- slider$minimum
spinbox$maximum <- slider$maximum
spinbox$singleStep <- slider$singleStep
```

There is no “pageStep” for a spin box. Since we are communicating a percentage, we specify “%” as the suffix for the text of the spin box:

```
spinbox$suffix <- "%"
```

It is also possible to set a prefix.

Both QSlider and QSpinBox emit the valueChanged signal whenever the value changes. We connect to the signal on both widgets to keep them synchronized:

```
f <- function(value, obj) obj$value <- value
qconnect(spinbox, "valueChanged", f, user.data = slider)
qconnect(slider, "valueChanged", f, user.data = spinbox)
```

We pass the other widget as the user data, so that state changes in one are forwarded to the other. A race condition is avoided, as valueChanged is emitted only when the value actually changes.