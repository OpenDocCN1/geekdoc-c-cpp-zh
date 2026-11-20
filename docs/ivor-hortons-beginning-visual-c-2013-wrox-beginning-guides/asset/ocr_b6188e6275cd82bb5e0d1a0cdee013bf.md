```
```cpp
CBrush aBrush;
aBrush.CreateHatchBrush(HS_DIAGCROSS, RGB(255, 0, 0)); // Define a brush object
```
```

# Using a Brush

To use a brush, you select the brush into the device context by calling the `SelectObject()` member of the CDC object much as you did for a pen. This member function is overloaded to support selecting brush objects into a device context. This selects the brush defined previously:

```
```cpp
CBrush* pOldBrush {pDC->SelectObject(&aBrush)}; // Select the brush into the DC
```
```

`SelectObject()` returns a pointer to the old brush, or `nullptr` if the operation fails. You use the pointer that is returned to restore the old brush in the device context when you are done.

There are seven standard brushes available that are identified by predefined constants. They are:

| GRAY_BRUSH | LTGRAY_BRUSH | DKGRAY_BRUSH |
| :--- | :--- | :--- |
| BLACK_BRUSH | WHITE_BRUSH | |
| HOLLOW_BRUSH | NULL_BRUSH | |

The names are quite self-explanatory. To use one, call the `SelectStockObject()` member of the CDC object, with the symbolic name for the brush that you want to use as the argument. To select the null brush that leaves the interior of a closed shape unfilled, you would write this:

```
```cpp
CBrush* pOldBrush {dynamic_cast<CBrush*>(pDC->SelectStockObject(NULL_BRUSH))};
```
```

pDC is a pointer to the CDC object, as before. You can also select one of a range of standard pens with the `SelectStockObject()` function. The symbols for standard pens are `BLACK_PEN`, `NULL_PEN` (which doesn't draw anything), and `WHITE_PEN`. `SelectStockObject()` works with a variety of object types. You've seen pens and brushes in this chapter but it also works for fonts. The return type for `SelectStockObject()` is `CGdiObject*`. `CGdiObject` is a base class for all the GDI object classes, so a pointer to this class type can store the address of any GDI object. You can store the pointer returned by `SelectObject()` or `SelectStockObject()` as type `CGdiObject*` and pass that to `SelectObject()` when you want to restore it. However, it is better to `dynamic_cast` the pointer value to the appropriate type so that you can keep track of the types of objects you are restoring.

The typical coding pattern for using a stock brush and later restoring the old brush when you're done is this:

```
```cpp
CBrush* pOldBrush {dynamic_cast<CBrush*>(pDC->SelectStockObject(NULL_BRUSH))};
```
```

```
```cpp
// draw something...
```
```

```
```cpp
pDC->SelectObject(pOldBrush); // Restore the old brush
```
```