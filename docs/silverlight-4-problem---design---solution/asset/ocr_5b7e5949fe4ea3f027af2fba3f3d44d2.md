```
```xml
<content type="application/xml">
    <m:properties>
        <d:ExerciseID m:type="Edm.Int32">2</d:ExerciseID>
        <d:UserID m:type="Edm.Int32">1</d:UserID>
        <d:ExerciseName>Treadmill</d:ExerciseName>
    </m:properties>
</content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(3)</id>
    <title type="text"> />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(3)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">3</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Jogging 5 Miles</d:ExerciseName>
        </m:properties>
    </content>
</entry>
<entry>
    <id>http://localhost:1044/FitnessTrackerService.svc/Exercises(4)</id>
    <title type="text"> />
    <updated>2009-05-29T03:59:17Z</updated>
    <author>
        <name />
    </author>
    <link rel="edit" title="Exercise" href="Exercises(4)" />
    <category term="DataServicesSample.Web.Exercise"
    scheme="http://schemas.microsoft.com/ado/2007/08/dataservices/schema" />
    <content type="application/xml">
        <m:properties>
            <d:ExerciseID m:type="Edm.Int32">4</d:ExerciseID>
            <d:UserID m:type="Edm.Int32">1</d:UserID>
            <d:ExerciseName>Baseball Practice</d:ExerciseName>
        </m:properties>
    </content>
</entry>
</feed>
```
```

Earlier, it was stated that for read operations to be supported by the ADO.NET Data Services, the context object properties that are being exposed must implement the IQueryable interface. If you wanted to expand the permission set to include full CRUD capabilities on the Foods and Exercises objects, the context object would also need to implement the IUpdateable interface. Unfortunately, no built-in implementation of this interface is available for custom business objects. In fact, currently only the Entity Framework has a full implementation of this interface that supports update, delete, and create methods from the data services.