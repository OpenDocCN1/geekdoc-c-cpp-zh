```
"LinuxContainerExample/"
RUN dotnet restore "LinuxContainerExample/LinuxContainerExample.csproj"
COPY . .
WORKDIR "/src/LinuxContainerExample"
RUN dotnet build "LinuxContainerExample.csproj" -c Release -o /app/build

FROM build AS publish
RUN dotnet publish "LinuxContainerExample.csproj" -c Release -o /app/publish /p:UseAppHost=false

FROM base AS final
WORKDIR /app
COPY --from=publish /app/publish .
ENTRYPOINT ["dotnet", "LinuxContainerExample.dll"]
```

Let us examine it line-by-line. The first line is the following:

```
FROM mcr.microsoft.com/dotnet/aspnet:7.0 AS base
```

This is where we are telling Docker to use mcr.microsoft.com/dotnet/aspnet:7.0 as the base image of our container. This is the standard runtime image for ASP.NET Core 7. Runtime image only has runtime components and no SDK, so it can be used to run an application but cannot be used to build it. We will use an intermediate image shortly. The next lines are as follows:

```
WORKDIR /app
EXPOSE 80
EXPOSE 443
```

This is where we set the app directory in the root of the container folder structure as our working directory and expose ports: 80 and 443 to the outside world. Port 80 is the default HTTP port, whereas port 443 is the default HTTPS port.

In the next two lines, we are setting the official .NET SDK image as the base image of an intermediate image and are setting the src folder in the root of this image as the working directory:

```
FROM mcr.microsoft.com/dotnet/sdk:7.0 AS build
WORKDIR /src
```

Then, we copy the project file into the LinuxContainerExample folder inside the working directory:

```
COPY ["LinuxContainerExample/LinuxContainerExample.csproj",
"LinuxContainerExample/"]
```