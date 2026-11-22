```
Btn.Text := Format ('At %d, %d', [X, Y]);
end;
```

Notice you need to add the FMX.StdCtrls unit to the uses statement to compile this event handler.

The effect of this code is to create buttons at mouse-click positions, with a caption indicating the exact location, as you can see in Figure 7.2. In the code above, notice in particular the use of the Self keyword, as the parameter of the Create method and as the value of the Parent property.

Figure 7.2: The output of the CreateComps application project example on a mobile device

![](bbox=[0.6, 0.29, 0.88, 0.61])

When writing a procedure like the code you've just seen, you might be tempted to use the Form1 variable instead of Self. In this specific example, that change wouldn't make any practical difference (although it wouldn't be good coding practice), but if there are multiple instances of a form, using Form1 would really be an error.

In fact, if the Form1 variable refers to a form of that type being created (generally the first one), and if you create two instances of the same form type, by clicking on any following forms the new button will always be displayed in the first one. Its owner and Parent will be Form1 and not the form on which the user has clicked.

In general, writing a method in which you refer to a particular instance of the same class when the current object is required is a really a bad, bad OOP practice.