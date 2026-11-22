note The support for virtual class method is connected with the support for virtual constructors (which are some sort of special purpose class methods). Both features are not found in many compiled and strongly typed OOP languages.

# Class Static Methods

Class static methods have been introduced in the language for platform compatibility. The differences between ordinary class methods and class static methods are that class static methods have no references to their own class (no self parameter indicating the class itself) and cannot be virtual.

Here is a simple example with some incorrect statements commented out, taken from the ClassStatic application project:

```
type
  TBase = class
  private
    tmp: Integer;
  public
    class procedure One;
    class procedure Two; static;
    ...
  end;

class procedure TBase.One;
begin
  // Error: Instance member 'tmp' inaccessible here
  // Show (tmp);
  Show ('one');
  Show (ClassName);
end;

class procedure TBase.Two;
begin
  Show ('two');
  // error: Undeclared identifier: 'self'
  // Show (self.ClassName);
  Show (ClassName);
  Two;
end;
```

In both cases you can call these class methods directly or invoke them through an object:

```
TBase.One;
TBase.Two;
```