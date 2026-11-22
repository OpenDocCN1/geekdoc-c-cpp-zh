The full name is required also when creating an instance, because this is the actual type name (while the generic, uninstantiated type name is like a type construction mechanism).

Using a specific type of the value of the key-value pair makes the code much more robust, as you can now only add TButton (or derived) objects to the key-value pair and can use the various methods of the extracted object. These are some snippets from the main form of the keyValueGeneric application project:

```
// FormCreate
kv := TKeyValue<TButton>.Create;

// Button1Click
kv.Key := 'myKey';
kv.Value := Sender as TButton;

// Button2Click
kv.Value := Sender as TButton; // was "Self"

// Button3Click
ShowMessage ('[' + kv.Key + ', ' + kv.Value.Name + ']');
```

When assigning a generic object in the previous version of the code we could add either a button or a form, now we can use only objects, a rule enforced by the compiler. Likewise, rather than a generic kv.Value.ClassName in the output we can use the component Name, or any other property of the TButton class.

Of course, we can also mimic the original program by declaring the key-value pair with an object type, like:

```
kvo: TKeyValue<TObject>;
```

In this version of the generic key-value pair class, we can add any object as value. However, we won't be able to do much on the extracted objects, unless we cast them to a more specific type. To find a good balance, you might want to go for something in between specific buttons and any object, requesting the value to be a component:

```
kvc: TKeyValue<TComponent>;
```

You can see corresponding code snippets in the same keyValueGeneric application project. Finally, we can also create an instance of the generic key-value pair class that doesn't store object values, but rather plain integers:

```
var
  kvi: TKeyValue<Integer>;
begin
  kvi := TKeyValue<Integer>.Create;
  tr
  kvi.Key := 'object';
  kvi.Value := 100;
  kvi.Value := Left;
  ShowMessage ('[' + kvi.Key + ', ' +
```