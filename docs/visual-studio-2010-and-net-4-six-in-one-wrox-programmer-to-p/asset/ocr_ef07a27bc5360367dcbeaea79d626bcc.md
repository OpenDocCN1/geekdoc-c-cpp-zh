```
<Mapping Space="C-S" xmlns=
"http://schemas.microsoft.com/ado/2008/09/mapping/cs">
<EntityContainerMapping StorageEntityContainer="WroxModelStoreContainer"
CdmEntityContainer="WroxEntities">
<EntitySetMapping Name="Products"><EntityTypeMapping TypeName="IsTypeOf
WroxModel.Product">MappingFragment StoreEntitySet="Product">
<ScalarProperty Name="ProductID" ColumnName="ProductID" />
</MappingFragment>
</EntityTypeMapping></EntitySetMapping>
</EntityContainerMapping>
</Mapping>
<!-- EDM Runtime content (DO NOT EDIT MANUALLY BELOW HERE) -->
<Designer xmlns="http://schemas.microsoft.com/ado/2008/10/edmx">
<DesignerInfoPropertySet>
<DesignerProperty Name="MetadataArtifactProcessing" Value=
"EmbedInOutputAssembly" />
</DesignerInfoPropertySet>
<Connection>
<DesignerInfoPropertySet>
<DesignerProperty Name="ValidateOnBuild" Value="true" />
<DesignerProperty Name="EnablePluralization" Value="True" />
<DesignerProperty Name="IncludeForeignKeysInModel" Value="True" />
</DesignerInfoPropertySet>
</Options>
</Designer>
<Diagrams>
<Diagram Name="WroxModel" ZoomLevel="73">
<EntityTypeShape EntityType="WroxModel.Product" Width=
"2.625" PointX="0.75" PointY="0.75" Height=
"5.0436002604166656" IsExpanded=
"true" />
</Diagram>
</Diagrams>
</edmx:Edmx>
```

# LINQ to Entities

The LINQ to Entities implementation of LINQ is an API that you can use to query data exposed by the EDM in a strongly typed way.

The following code snippet is an example of a LINQ to Entities query:

```
WroxModel.WroxEntities context = new WroxModel.WroxEntities();
var result = from product in context.Products
             select product;
foreach (var p in result)
Console.WriteLine (p.ProductName);
```

As you can see from this example, once the EDM is created, the process to query the entities is just the same as other types of LINQ queries.