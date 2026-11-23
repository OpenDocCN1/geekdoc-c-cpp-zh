
![](img/855329d412afe94041d9d66af91073f1_483_0.png)

### FIGURE 11-3

![](img/855329d412afe94041d9d66af91073f1_483_1.png)

### FIGURE 11-4

```
metadata=res://*/PubModel.csdl|res://*/PubModel.ssdl|
res://*/PubModel.msl;provider=System.Data.SqlClient;
provider connection string="Data Source=.\\SQLEXPRESS;
Initial Catalog=pubs;Integrated Security=True;MultipleActiveResultSets=True"
```

Ignoring the first few sections, you can see the “normal” connection string contained within this connection. The reason it has the additional sections is because this connection string will be used by all three layers (storage, conceptual, and mapping), not just the connection to the database. The three additional parts of the connection string identify the files that will define the structure of each layer.

Next, just as with LINQ to SQL, you can choose the database objects you would like to include in your model. For now, just select the authors, titleauthor, and titles tables (see Figure 11-5) and click Finish.

Figure 11-6 shows the resulting model in Visual Studio. Notice that it includes the relationships between the three tables in the model in addition to creating properties that represent the columns in the database.

![](img/855329d412afe94041d9d66af91073f1_483_2.png)

### FIGURE 11-5

![](img/855329d412afe94041d9d66af91073f1_483_3.png)

### FIGURE 11-6

Finally, the wizard has created a number of *navigation properties* that represent the foreign key relationships. You can explore your model within this designer window or use the Model Browser pane that opens in Visual Studio (see Figure 11-7) which you can view by selecting View ➤ Other Windows ➤ Entity Data Model Browser.

Build the application but don’t run it yet. Once you have it built, select the Show All Files option in the Solution Explorer (see Figure 11-8). If you navigate into the generated .edmx folder, you will find the three generated XML files. The following code shows a portion of the CSDL file, which is the conceptual model:

```
<?xml version="1.0" encoding="utf-8"?>
<Schema Namespace="PubModel" Alias="Self"
xmlns="http://schemas.microsoft.com/ado/2009/02/edm/ssdl"
xmlns:cg="http://schemas.microsoft.com/ado/2006/04/codegeneration"
xmlns:store="http://schemas.microsoft.com/ado/2007/12/edm/EntityStoreSchemaGenerator">
<EntityContainer Name="PubEntities" annotation:LazyLoadingEnabled="true">
<EntitySet Name="authors" EntityType="PubModel.author" />
<EntitySet Name="titles" EntityType="PubModel.title" />
<EntitySet Name="titleauthors" EntityType="PubModel.titleauthor" />
<AssociationSet Name="FK_titleauthor_id_oc4aeb877"
Association="PubModel.FK_titleauthor_au_id_0C4AEB877">
<End Role="authors" EntitySet="authors" />
<End Role="titleauthor" EntitySet="titleauthors" />
</AssociationSet>
<AssociationSet Name="FK_titleauthor_title_0D4FC0B0"
Association="PubModel.FK_titleauthor_title_0D4FC0B0">
<End Role="title" EntitySet="titles" />
<End Role="titleauthor" EntitySet="titleauthors" />
</AssociationSet>
</EntityContainer>
<EntityType Name="author">
<Key>
<PropertyRef Name="au_id" />
</Key>
<Property Name="au_id" Type="uniqueidentifier" Nullable="false" MaxLength="11" Unicode="false" FixedLength="true" />
<Property Name="au_lname" Type="String" Nullable="false" MaxLength="40" Unicode="false" FixedLength="true" />
<Property Name="au_fname" Type="String" Nullable="false" MaxLength="20" Unicode="false" FixedLength="true" />
<Property Name="phone" Type="String" Nullable="false" MaxLength="12" Unicode="false" FixedLength="true" />
<Property Name="address" Type="String" MaxLength="40" Unicode="false" />
<Property Name="city" Type="String" MaxLength="20" Unicode="false" />
<Property Name="state" Type="String" MaxLength="2" Unicode="false" FixedLength="true" />
<Property Name="zip" Type="String" MaxLength="5" Unicode="false" FixedLength="true" />
<Property Name="contract" Type="Boolean" Nullable="false" />
<NavigationProperty Name="titleauthors" FromRole="authors" ToRole="titleauthor" Relationship="PubModel.FK_titleauthor_au_id_0C4AEB877" />
</EntityType>
...
```

![](img/855329d412afe94041d9d66af91073f1_484_0.png)

### FIGURE 11-7

This snippet shows some of the main terms you will see repeatedly throughout your work with the Entity Framework. The EntityType defines one of your objects — in this case, the author class. The collection of authors is defined as an EntitySet. There are AssociationSets that define the relationships between the various EntityTypes. Finally, there is an EntityContainer that groups everything. One point to notice is that each of the Property elements in the XML file has a Type attribute. This attribute uses Visual Basic data types, rather than database-specific types. This XML file will be updated as you change your conceptual model.

If you look at one of the generated types in the Class View window (see Figure 11-9), you will see that it inherits from EntityObject. The EntityType class in turn inherits from StructuralObject and contains three properties — EntityState, EntityKey, and EntityReference — and three methods — EntityPropertyChanged, PropertyChanged, and PropertyChanging. The members of these three interfaces give you some idea of what the generated classes are capable of:

- They are able to identify one another via one or more key properties.
- They are aware of changes to their properties; therefore, you will be able to identify changed objects and/or properties without requiring a trip back to the database.
- They track their relationship to one or more other EntityObjects.

## Storage Model

The storage model XML initially looks similar to the conceptual model XML (see the generated PubModel.ssdl file in the Solution Explorer View).

```
<?xml version="1.0" encoding="utf-8"?>
<Schema Namespace="PubModel.Store" Alias="Self" Provider="System.Data.SqlClient"
ProviderManifestToken="2008"
xmlns:store="http://schemas.microsoft.com/ado/2007/12/edm/EntityStoreSchemaGenerator"
xmlns="http://schemas.microsoft.com/ado/2009/02/edm/ssdl">
<EntityContainer Name="PubModelStoreContainer">
<EntitySet Name="authors" EntityType="PubModel.Store.authors"
store:Type="Tables" Schema="dbo" />
<EntitySet Name="titleauthor" EntityType="PubModel.Store.titleauthor"
store:Type="Tables" Schema="dbo" />
<EntitySet Name="titles" EntityType="PubModel.Store.titles"
store:Type="Tables" Schema="dbo" />
<AssociationSet Name="FK_titleauthor_au_id_0CBA8B77"
Association="PubModel.Store.FK_titleauthor_au_id_0CBA8B77">
<End Role="authors" EntitySet="authors" />
<End Role="titleauthor" EntitySet="titleauthor" />
</AssociationSet>
<AssociationSet Name="FK_titleauthor_title_id_0DAF0CB0" Association="PubModel.Store.FK_titleauthor_title_id_0DAF0CB0">
<End Role="titles" EntitySet="titles" />
<End Role="titleauthor" EntitySet="titleauthor" />
</AssociationSet>
</EntityContainer>
<EntityType Name="authors">
<Key>
<PropertyRef Name="au_id" />
</Key>
<Property Name="au_id" Type="varchar" Nullable="false" MaxLength="11" />
<Property Name="au_lname" Type="varchar" Nullable="false" MaxLength="40" />
<Property Name="au_fname" Type="varchar" Nullable="false" MaxLength="20" />
<Property Name="phone" Type="char" Nullable="false" MaxLength="12" />
<Property Name="address" Type="varchar" Nullable="true" MaxLength="40" />
<Property Name="city" Type="varchar" MaxLength="20" />
<Property Name="state" Type="char" MaxLength="2" />
<Property Name="zip" Type="char" MaxLength="5" />
<Property Name="contract" Type="bit" Nullable="false" />
</EntityType>
...
```

Code snippet from SimpleEF

One major difference between this file and the earlier conceptual model is that the types in the storage model are SQL Server data types. In addition, unlike the conceptual model file, this file will not change as you update your Entity Framework model, as it is tied to the database structure.

## Mapping Model

Finally, you have the third XML file, the mapping schema language (MSL) file:

```
<?xml version="1.0" encoding="utf-8"?>
<Mapping Space="C-S" xmlns="http://schemas.microsoft.com/ado/2008/09/mapping/cs">
<EntityContainerMapping
CdmEntityContainer="PubEntities"
StorageEntityContainer="PubModelStoreContainer">
<EntitySetMapping Name="authors">
<EntityTypeMapping TypeName="IsTypeOf(PubModel.author)">
<MappingFragment StoreEntitySet="authors">
<ScalarProperty Name="au_id" ColumnName="au_id" />
<ScalarProperty Name="au_lname" ColumnName="au_lname" />
<ScalarProperty Name="au_fname" ColumnName="au_fname" />
<ScalarProperty Name="phone" ColumnName="phone" />
<ScalarProperty Name="address" ColumnName="address" />
<ScalarProperty Name="city" ColumnName="city" />
<ScalarProperty Name="state" ColumnName="state" />
<ScalarProperty Name="zip" ColumnName="zip" />
<ScalarProperty Name="contract" ColumnName="contract" />
</MappingFragment>
</EntityTypeMapping>
</EntitySetMapping>
</EntityContainerMapping>
</Mapping>
...
```

Code snippet from SimpleEF

This may seem like a great deal of overhead, as it appears to map properties of the classes to the identical fields of tables. However, as you customize the conceptual model, the mapping model will change to reflect the new structure. As the Entity Framework supports mapping a single object to multiple tables, or vice versa, this mapping model increases in importance, and is the core benefit of using a framework such as Entity Framework.

## LINQ to Entities

Just as there is LINQ to SQL, LINQ to XML, and LINQ to objects, there is also a LINQ syntax for working with Entity Framework models. The syntax is very similar to that used by LINQ to SQL, in that a context object is used as your access point to the exposed classes. You first create an instance of that context
