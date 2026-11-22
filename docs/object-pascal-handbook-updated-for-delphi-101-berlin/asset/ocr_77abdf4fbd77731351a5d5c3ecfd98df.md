```
for attrib in attributes do
    if attrib.InheritsFrom (attribclass) then
    Exit (True);
end;
```

The HasAttribute function is called by the RttiAttrib program while checking for a given attribute or any of them:

```
var
context: TRttiContext;
aType: TRttiType;
aMethod: TRttiMethod;
begin
aType := context.GetType(TMyClass);
for aMethod in aType.GetMethods do
if HasAttribute (aMethod, SimpleAttribute) then
Show (aMethod.name);
for aMethod in aType.GetMethods do
if HasAttribute (aMethod, TCustomAttribute) then
Show (aMethod.name);
```

The effect is to list methods marked with the given attributes, as described by further Log calls which I've omitted from the listing above:

+   - Methods marked with [Simple] attribute
+   - One
+   - Methods marked with any attribute
+   - One
+   - Two

Rather than simply describing attributes, what you generally do is add some independent behavior determined by the attributes of a class, rather than its actual code. As an example, I can inject a specific behavior in the previous code: The goal could be calling all methods of a class marked with a given attribute, considering them as parameterless methods.

```
procedure TForm39.btnInvokeIfZeroClick(Sender: TObject);
var
context: TRttiContext;
aType: TRttiType;
aMethod: TRttiMethod;
aTarget: TMyClass;
zeroParams: array of TValue;
begin
aTarget := TMyClass.Create;
try
aType := context.GetType(aTarget.ClassType);
for aMethod in aType.GetMethods do
if HasAttribute (aMethod, SimpleAttribute) then
aMethod.Invoke(aTarget, zeroParams);
finally
```