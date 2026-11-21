# The syntax for creating a structure

```
public struct StructureName
{
   structure members...
}
```

# A Product structure

```
public struct Product
{
   private string code;
   private string description;
   private decimal price;

   public Product(string code, string description, decimal price)
   {
      this.code = code;
      this.description = description;
      this.price = price;
   }
   public string Code
   {
      get
      {
         return code;
      }
      set
      {
         code = value;
      }
   }
   .
   .
   .
   public string GetDisplayText(string sep)
   {
      return Code + sep + Price.ToString("c") + sep + Description;
   }
}
```

# Description

+   - A structure is similar to a class, but it represents a value type, not a reference type.
+   - A structure can contain the same types of members as a class, including fields, properties, methods, constructors, and events. You can't use auto-implemented properties with structures, though.
+   - A structure can't include an empty constructor because the compiler always generates one. This default constructor initializes the instance variables to default values just as the default constructor for a class does.
+   - A structure can contain constructors that accept parameters. A constructor that accepts parameters must initialize all the instance variables of the structure.
+   - To initialize an instance variable, a constructor must refer directly to that variable. It can't refer to the property associated with a variable like a constructor for a class can.