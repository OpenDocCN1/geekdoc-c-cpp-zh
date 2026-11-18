is that ASP.NET Core supports dependency injection of gRPC client components. This is what we will have a look at next.

# # Using gRPC client factory and dependency injection

We will now create an ASP.NET Core MVC application called GrpcMvcClient. This can be done by executing the following command from the CLI:

```
dotnet new mvc -o GrpcMvcClient
```

All the client functionality, including dependency injection, can then be added by installing the following NuGet package:

```
Grpc.AspNetCore.Server.ClientFactory
```

If you want to potentially use your application as both a gRPC client and a gRPC server, you can just install the Grpc.AspNetCore package instead. It will contain all the necessary client packages, including the preceding one.

We then need to copy the Protos folder from the BasicGrpcClient project folder we have created earlier into the GrpcMvcClient one. Then, we need to register the proto file inside the GrpcMvcClient.csproj file. We can either use the same markup that we have used inside the BasicGrpcClient.csproj or we can apply this alternative markup instead:

```
```xml
<ItemGroup>
  <None Update="Protos\\greet.proto">
    <GrpcServices>Client</GrpcServices>
  </None>
</ItemGroup>
```
```

Next, we will register our gRPC client for dependency injection. To do this, we will first add the following statement to the top of the Program.cs file:

```
using GrpcServiceApp;
```

Then, we will add the following anywhere before the app variable is created:

```
```csharp
builder.Services.AddGrpcClient<Greeter.GreeterClient>(o =>
{
    o.Address = new Uri("https://localhost:7222");
});
```
```

Please note that the input into the constructor of the Uri class is the URL of the gRPC server application. The port number in your instance will probably be different.