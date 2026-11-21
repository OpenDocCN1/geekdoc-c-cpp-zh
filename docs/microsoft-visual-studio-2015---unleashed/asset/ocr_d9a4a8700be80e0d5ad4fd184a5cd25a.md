```
```csharp
Solution solution = _applicationObject.Solution;
Project project = solution.Projects.Item(0) as Project;

if (project.Saved)
{
    solution.Remove(project);
}
else
{
    //
}
```
```