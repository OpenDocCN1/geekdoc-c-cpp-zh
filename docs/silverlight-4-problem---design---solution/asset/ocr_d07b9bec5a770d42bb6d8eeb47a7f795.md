```
<fitnesstrackerplus:ExerciseContext />
<ria_controls:DomainDataSource.DomainContext>
<ria_controls:DomainDataSource>
```

# Code snippet ExerciseLog.xaml

By setting AutoLoad to true, the DomainDataSource will go ahead and perform the query automatically and load the requested entities into the underlying DomainContext when the page is loaded. With the DomainDataSource declaration complete you then need to modify the DataGrid controls to ensure that the ItemsSource property is bound to the data loaded by the DomainDataSource with the following code:

![](bbox=[0.03, 0.3, 0.08, 0.35])

```
<data:DataGrid x:Name="CardioLogGrid" ItemsSource="{Binding Path=Data, ElementName=CardioData}"
<data:DataGrid x:Name="WeightTrainingLogGrid" ItemsSource="{Binding Path=Data, ElementName=WeightTrainingData}"
<data:DataGrid x:Name="ActivityLogGrid" ItemsSource="{Binding Path=Data, ElementName=ActivityData}"
```

# Code snippet ExerciseLog.xaml

If the GetExerciseLogEntries method required no additional parameters, your work would be complete and loading the page would result in all three DataGrid controls being loaded with data from the DomainDataSource. In reality, because the GetExerciseLogEntries method actually requires both the ID of the current user and the entry date, the specified query method will fail. That being said, it would appear that there is still some additional work to complete in order to get this working for your solution. Let's start by taking a quick look at how the DomainContext is used in each of these DomainDataSource controls. Right now, each control has its own DomainContext defined. Because all three will effectively be loading data from the same table but filtering according to the requirements, you should be able to share a common DomainContext object across all three of the DomainDataSource controls. In order to do this, you need to add a new ExerciseContext to the page.Resources section at the top of the page.

![](bbox=[0.03, 0.68, 0.08, 0.73])

```
<navigation:Page.Resources>
<fitnesstrackerplus:ExerciseContext x:Key="ExerciseContext" />
</navigation:Page.Resources>
```

# Code snippet ExerciseLog.xaml

Next you need to modify all three DomainDataSource controls to point to this ExerciseContext instance in the XAML code:

![](bbox=[0.03, 0.82, 0.08, 0.87])

```
<ria_controls:DomainDataSource x:Name="CardioData"
QueryName="GetExerciseLogEntries" AutoLoad="True"
DomainContext="{StaticResource ExerciseContext}"
</ria_controls:DomainDataSource>
<ria_controls:DomainDataSource x:Name="WeightTrainingData"
```