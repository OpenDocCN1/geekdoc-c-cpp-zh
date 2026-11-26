# Declaring the Hash Object

You declare a hash object using the DECLARE statement.

General form, DECLARE statement:

```
DECLARE object variable <<<argument_tag-1: value-1<,...argument_tag-n: value-n>>>;
```

object specifies the component object.

variable specifies the variable name for the component object.

arg_tag specifies the information that is used to create an instance of the component object.

value specifies the value for an argument tag. Valid values depend on the component object.

where

Valid values for object are as follows:

+   * hash indicates a hash object.
+   * hiter indicates a hash iterator object.

> Note: The hash iterator object retrieves data from the hash object in ascending or descending key order.

The following DECLARE statement creates a hash object named Goal.

```
data work.difference (drop= goalamount);
   length goalamount 8;
   if N_ = 1 then do;
      declare hash goal;
```

At this point, you have declared the variable Goal. It has the potential to hold a component object of the type hash.

> Note: The DECLARE statement is an executable statement.

# Instantiating the Hash Object

You use the _NEW_ statement to instantiate the hash object.