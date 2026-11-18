# # Setting up gRPC server

.NET SDK already has an ASP.NET Core project template with all the required gRPC service dependencies along with some basic code samples. Let us now use this template to create a project and call it GrpcServiceApp. If you are using an IDE, you can use the **ASP.NET Core gRPC Service** template to create the project from. Otherwise, you can create the project by executing the following command in a terminal:

```
dotnet new grpc -o GrpcServiceApp
```

Once the project is created, we can have a look at its structure.

# ## ASP.NET Core gRPC project structure

The project that gets created resembles a basic ASP.NET Core application. However, it has some additional components. One of them is the **Protos** folder, which contains files with the `.proto` extension. The other one is the **Services** folder, which contains the classes that implement the service definitions from the `.proto` files. The structure of the project is demonstrated in _figure 9.1_:

![](bbox=[0.35, 0.48, 0.63, 0.65])

Figure 9.1: gRPC Service project structure

Here is our opportunity to have a closer look at the structure of a typical **proto** file. If we open the **greet.proto** file in the **Protos** folder, we can see that it starts with the following statement:

```
syntax = "proto3";
```

This indicates that we are using version 3 of Protobuf, which, at the time of writing, is the most recent protocol version. Then, there is the following statement:

```
option csharp_namespace = "GrpcServiceApp";
```