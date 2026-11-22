+   - TRttiProcedureType
+   - TRttiClassRefType
+   - TRttiEnumerationType
+   - TRttiSetType
+   - TRttiStringType
+   - TRttiAnsiStringType
+   - TRttiFloatType
+   - TRttiArrayType
+   - TRttiDynamicArrayType
+   - TRttiVariantArrayType
+   - TRttiOrdinalType
+   - TRttiMember
+   - TRttiField
+   - TRttiProperty
+   - TRttiInstanceProperty
+   - TRttiIndexedProperty
+   - TRttiMethod
+   - TRttiParameter
+   - TRttiPackage
+   - TRttiManagedField

Each of these classes provides specific information about the given type. As an example, only a TRttiInterfaceType offers a way to access to the interface GUID.

> **note** In the first implementation of the Rtti unit there was no RTTI object to access indexed properties (like the strings[] of a TStringList). This was later added and it is now available, making the run-time type information really complete.

# # RTTI Objects Lifetime Management and the TRttiContext record

If you look at the source code of the btnTypesListClick method listed earlier, there is something that looks quite wrong. The GetTypes call returns an array of types, but the code doesn't free these internal objects.

The reason is that the TRttiContext record structure becomes the effective owner of all of the RTTI objects that are being created. When the record is disposed (that is, when it goes out of scope), an internal interface is cleared invoking its own destructor that frees all of the RTTI objects that were created through it.

The TRttiContext record actually has a dual role. On one side it controls the life-time of the RTTI objects (as I just explained), on the other hand it caches RTTI information that is quite expensive to recreate with a search. That's why you might want to keep reference to the TRttiContext record alive for an extended period, allowing you to keep accessing the RTTI objects it owns without having to recreate them (again, the time consuming operation).