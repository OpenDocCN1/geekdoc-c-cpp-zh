anders aber ist das Verhalten, wenn Sie ein Tablet mit Toucheingabe oder den Simulator verwenden. Hier wird beim Fokuseraum eine zusätzliche virtuelle Tastatur eingeblendet, die überhaupt erst eine Texteingabe ermöglicht:

![](bbox=[0.12, 0.18, 0.72, 0.51])

Je nach Einsatzzweck können Sie diese Tastatur auch anpassen. Nutzen Sie dafür die InputScope-Eigenschaft, die Sie allerdings nur recht umständlich setzen können:

```
<TextBox Text="Eingabetext">
    <TextBox.InputScope>
        <InputScope>
            <InputScope.Names>
                <InputScopeName NameValue="Number"/>
            </InputScope.Names>
        </InputScope>
    </TextBox.InputScope>
</TextBox>
```

Für deutsche Apps sind folgende Werte relevant:

+   * Url
+   * EmailSmtpAddress
+   * Number
+   * TelephoneNumber