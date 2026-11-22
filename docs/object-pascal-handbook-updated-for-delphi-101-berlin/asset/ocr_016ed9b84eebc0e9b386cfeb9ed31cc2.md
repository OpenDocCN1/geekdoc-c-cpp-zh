```
end;
finally
slist.Free;
end;
end;
```

This code produces a rather long list with hundreds of data types, with the actual number depending on the platform and the version of the compiler, as you can see in Figure 16.1. Notice that the image lists types from the RTTI unit, covered in the next section.

Figure 16.1:
The output of the
TypesList application
project

![](bbox=[0.65, 0.3, 0.88, 0.59])

# The RTTI Classes in the Rtti Unit

In the following list, you can see the entire inheritance graph for the classes that derive from the abstract TRttiObject class and are defined in the System.Rtti unit:

```
TRttiObject (abstract)
TRttiNamedObject
TRttiType
TRttiStructuredType (abstract)
TRttiRecordType
TRttiInstanceType
TRttiInterfaceType
TRttiOrdinalType
TRttiEnumerationType
TRttiSetType
TRttiArrayType
TRttiInvokeableType
TRttiMethodType
```